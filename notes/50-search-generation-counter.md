# 生成失败后减一，为什么没有重试同一轮

搜索预算可以按外层迭代、生成调用、已评估候选或成功入档数计量。这些数量只有在一切顺利时才可能接近。失败路径必须按实际控制流记账，不能从变量名或一条减法语句推断重试次数。

## 固定ADAS循环的推进方式

固定`search`函数使用`for n in range(start,args.n_generation)`。新方案生成及反思在try内；异常分支执行`n-=1`并continue。Python的for下一轮会从range迭代器取得下一个值，再赋给n，局部减一不会把迭代器退回去。后面`if not acc_list`分支也使用相同减一/continue写法。

构造`start=0,n_generation=3`，让每轮第一次生成调用都抛异常，原函数记录为：

| range给出的n | 显示轮号n+1 | 异常后局部n | 下一轮拿到的n |
| ---: | ---: | ---: | ---: |
| 0 | 1 | -1 | 1 |
| 1 | 2 | 0 | 2 |
| 2 | 3 | 1 | 无，循环结束 |

三次外层迭代、三次失败调用、零个新候选入档；没有因为减一额外获得三次尝试。这个桩例不发模型请求，也不代表作者运行失败率。它只说明该控制流的预算单位是range迭代机会，而不是保证成功入档三条。

## 一轮内部也可能有多次生成

正常构思路径先生成一个方案，再做两次反思，每次都调用生成辅助函数。随后评估/调试循环还可能调用它修订代码。因此“一代”既不等于一次模型辅助调用，也不等于一条成功候选。辅助函数内部的网络重试又是另一层，不能由本循环的次数直接推出真实API请求数。

明确记录外层序号、每次辅助调用、候选身份、评估尝试与入档事件，可以分别回答“用掉多少机会”和“得到多少可比较结果”。入档记录少于迭代上限不必自动表示程序中断；也可能是失败后跳过了机会，或恢复起点不为零。

## 如果目标确实是累计成功数

需要用显式的成功计数推进，并为总尝试、调用成本或时间设置独立终止条件。只换成“未成功就一直重试”会在持续失败时没有有限上界。对失败的处理可以是终止、跳过或有界重试，但应在协议中说明，不能一边按尝试给预算，一边按成功数描述产出保证。

练习：`for n in range(2,5)`中每轮都执行n-=1，循环体仍被进入几次，进入时n依次是什么？答案：三次，2/3/4。减一只改变当前绑定，不改变range迭代器。

来源：ADAS固定提交`2702bee8fefda42255efc5be9f60e3bd3db96ae4`的[`_mmlu/search.py`，`search`](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mmlu/search.py)。提取原函数，用本地异常桩核对三次迭代及零入档；未运行SDK、模型或基准。Codex辅助整理。

## B补写：成功目标与硬尝试预算的两个计数器

设目标为3个新成功候选，总尝试硬上限5。一次尝试包括生成、按固定协议评价、校验代码与分数身份并成功入档；任一环节失败都消耗一次尝试但不增加成功数。下面伪代码另要求每次尝试内部有有限超时和调用上限，否则外层次数有界仍不能保证墙钟时间有界。

```text
successful_candidates = 0
total_attempts = 0
while successful_candidates < 3 and total_attempts < 5:
    total_attempts += 1
    outcome = attempt_with_finite_limits()
    persist_attempt(total_attempts, outcome)
    if outcome is VERIFIED_AND_COMMITTED_SUCCESS:
        successful_candidates += 1
stop_reason = TARGET_REACHED if successful_candidates == 3 else ATTEMPT_LIMIT
```

| 尝试 | 本次结果 | total_attempts | successful_candidates | 下一动作 |
| ---: | --- | ---: | ---: | --- |
| 1 | 失败 | 1 | 0 | 继续 |
| 2 | 失败 | 2 | 0 | 继续 |
| 3 | 成功 | 3 | 1 | 继续 |
| 4 | 成功 | 4 | 2 | 继续 |
| 5 | 成功 | 5 | 3 | 目标达到，退出 |

若五次均失败，成功计数始终0，总计数依次1至5，第五次后条件total_attempts<5为假，带ATTEMPT_LIMIT退出，不发第六次调用。循环不变量为0≤successful_candidates≤total_attempts≤5；每次进入循环前成功数小于3且每次至多加1，因此结束时成功数也至多3。这个上界控制尝试次数，不保证一定得到3条成功结果；失败是否可重试仍由尝试策略明确规定，失败日志不得丢弃。本节为B新增的设计及手算账本，未运行模型或测量时间、费用。
