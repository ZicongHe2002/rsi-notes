# 并发结果先回来，为什么不能直接按这个顺序贴回样本

任务提交顺序与完成顺序可以不同。准确率总数碰巧相同，也不能证明逐样本结果对应正确；若将异步到达的结果直接配给输入位置，会把一个候选的通过状态写给另一个候选。

## 固定HumanEval的身份恢复路径

原评价器给同一task_id的每个completion分配递增completion_id，再通过as_completed收集结果。返回记录带这两个标识；每题结果先存成(completion_id,result)元组，随后result.sort按局部编号排序。combine_results再次按原输入流遍历，从相应任务的有序列表pop(0)取回结果。

只执行原排序循环和合并函数，构造输入与到达顺序，不启动线程或功能检查器：

| 原输入位置 | 样本身份 | 正确对应状态 |
| --- | --- | --- |
| 0 | A题，completion 0 | passed=True |
| 1 | B题，completion 0 | passed=True |
| 2 | A题，completion 1 | passed=False |

构造到达顺序为A1失败、B0通过、A0通过。原排序再回填得到[True,True,False]；若在这个本地对照中省略排序，同一合并函数会写成[False,True,True]。两者通过总数都是2，逐样本标签却不同。

## 为什么任务内编号仍需要题目键

A0和B0的completion_id都为0，不代表同一个样本。这里的身份是(task_id,completion_id)组合，不能只用局部编号在全局连接结果。原分组和排序共同恢复对应关系；不能只说“有一个id字段，所以自然安全”。

该路径还依赖再次读取的样本文件与首次提交时具有相同的每题顺序。若两次读取之间换了输入，局部顺序关联可能失去原含义；本篇没有修改文件或测试这种并发变更，只明确恢复协议需要固定输入。

## 保留身份再汇总

先按稳定样本键核对结果完整性和唯一性，再计算逐题通过数与总体指标。单独核对总通过数无法发现上述交换；如果需要追踪具体失败、缓存或重试，应保存候选摘要、任务键和尝试编号，说明多次尝试如何选取最终状态。

练习：A0与B0都返回通过，能否用completion_id=0去重结果？答案：不能；它们属于不同task_id，去重会丢掉真实样本。

来源：[HumanEval固定提交b9453e8的结果收集、排序和combine_results](https://github.com/openai/human-eval/blob/b9453e8f1865df0a0057a1383767caa400acfbcf/human_eval/evaluation.py)。源码Git blob已核对，原排序/合并AST配合构造记录实际执行；未运行线程、候选代码、功能测试器或模型。Codex辅助整理。

## B补写：拒绝重复、缺失和未知键的显式连接器

下面是教学连接器；sample_keys是固定输入顺序的(task_id, completion_id)列表，arrivals是任意到达顺序的(key, passed)对。它不依赖完成顺序，且不允许字典赋值静默吞掉重复结果。

```python
def join_results(sample_keys, arrivals):
    expected = set(sample_keys)
    if len(expected) != len(sample_keys):
        raise ValueError('duplicate sample key')
    by_key = {}
    for key, passed in arrivals:
        if key not in expected:
            raise ValueError('unknown result key')
        if key in by_key:
            raise ValueError('duplicate result key')
        by_key[key] = passed
    if expected != by_key.keys():
        raise ValueError('missing result key')
    return [by_key[key] for key in sample_keys]
```

B实际把A1=False、B0=True、A0=True按这个顺序输入，恢复A0/B0/A1为[True,True,False]；追加A1得到duplicate result key，删除最后A0得到missing result key，追加C0得到unknown result key。检查总通过数无法取代这些身份检查，因为交换A0/A1仍总共通过2项。

若一个候选可以重试，完整事件键还应包含attempt_id；在调用此连接器前按预先定义的策略选择每个候选的最终结果，例如取最终完成的指定尝试，或把终止状态单独记录。不能把重复键默认为“最后到达覆盖之前”，那会将调度顺序变成评价政策。本文只执行内存中的构造记录连接，未启动线程、执行候选或运行功能测试器。
