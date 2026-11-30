# 区间端点换了置信水平，文字标签为什么也必须跟着换

数值端点与报告元数据共同定义一条区间。函数参数可以正确改变尾部分位数，但输出文字若仍写固定水平，读者就无法按标签理解结果。对自动搜索中交给后续代理阅读的fitness字符串，这个对应关系同样需要核对。

## 固定ADAS函数的参数与标签

固定`bootstrap_confidence_interval`接受confidence_level，默认.95；它用(1-level)/2与(1+level)/2选择下上分位数。最终返回字符串的前缀却固定为`95% Bootstrap Confidence Interval`。默认.95时两者一致；不能据此说作者默认结果标签错误。只有改用其他水平时，参数语义与文字会不一致。

为只核对这一点，构造输入[0,1]，让四次有放回重采样恰好依次为[0,0]、[0,1]、[1,0]、[1,1]，对应均值排序后为[0,.5,.5,1]。这是人为固定的四次重采样清单，不是一次真实基准数据，也不用于声称区间覆盖良好。

| level参数 | 尾部分位数 | 按默认线性插值的端点 | 原函数返回的水平文字 |
| --- | --- | --- | --- |
| .80 | 10%与90% | .15与.85 | 95% |
| .95 | 2.5%与97.5% | .0375与.9625 | 95% |

例如10%分位点位置为(4-1)×.1=.3，在0和.5之间插值得.15。两次都显示中位数50%。本地使用NumPy 2.3.5真实mean/percentile，只把随机choice替换为上述清单；原函数80%参数得到文字`95% ... (15.0%,85.0%)`，验证了数值与标签可分离。四次样本太少，不把它当作实用bootstrap设置。

## 参数不等于覆盖率证明

即使标签改成80%或95%，也只是说明所选的bootstrap分位数水平，不自动证明对任何任务分布、样本量和依赖结构都具有相同频率学覆盖率。重采样单元、候选选择过程、边界数据及有限重采样误差仍需要与评价目标一致；更换文字不能修复这些统计条件。

保存结构化的level、端点、方法、重采样次数与抽样单位，再由同一元数据生成可读文本，可以减少后续代理从字符串猜协议的需要。需要复现具体数值时，还应记录随机数生成器及状态或种子、数值库版本和分位数插值约定；这些信息不制造新的独立任务。

练习：把level改成.90但只改端点不改固定95%前缀，能否称为正确标注的95%区间？答案：不能；端点来自5%和95%分位数，对应的是所指定的90%中央分位区间，固定文字不能改变计算定义。

来源：ADAS固定提交`2702bee8fefda42255efc5be9f60e3bd3db96ae4`的[`_mmlu/utils.py`，`bootstrap_confidence_interval`](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mmlu/utils.py)，Git blob核对为`bc85d186e4e5b2f974192a5c7155d28f82f88006`。仅运行本地固定重采样的数值核对，未运行模型、真实基准或覆盖率模拟。Codex辅助整理。

## B补写：先验证参数，再从同一记录生成标签

以下是新设计伪代码，输入为非空一维有限数值成绩，重采样单元固定为列表元素；这里只定义均值的percentile方法，不将它冒充原函数已经实现的校验：

```text
bootstrap_summary(data, level, resamples, rng):
    require data is a nonempty finite numeric 1D sequence
    require level is a finite real number and 0 < level < 1
    require resamples is a positive integer, excluding booleans
    means = repeat resamples times:
        mean(rng.sample_with_replacement(data, size=len(data)))
    alpha = (1 - level) / 2
    return {level: level,
            lower: quantile(means, alpha, interpolation=LINEAR),
            upper: quantile(means, 1-alpha, interpolation=LINEAR),
            method: PERCENTILE_MEAN, resamples: resamples}

format_summary(record):
    return format_level(record.level) + ' bootstrap percentile interval: ' +
           format_endpoints(record.lower, record.upper)
```

| 输入边界 | 明确处理 | 不允许的替代 |
| --- | --- | --- |
| 空data | 返回带EMPTY_DATA原因的参数错误，无区间 | 不把空均值填成0或[0,0] |
| resamples=0 | 返回INVALID_RESAMPLES，无区间 | 不对空重采样均值列表求分位数 |
| resamples为负、非整数或布尔值 | 同样拒绝 | 不依赖隐式截断或把True当1次 |
| level≤0或≥1，或NaN/无穷 | 返回INVALID_LEVEL，无区间 | 不静默夹到边界或仍输出95% |
| 非一维、非数值或非有限data | 返回INVALID_DATA | 不静默丢弃行改变分母 |

可读百分比标签必须从record.level生成，且保留足以区分所用水平的精度；原始level和未舍入端点仍在结构化记录中。重采样次数、生成器状态、数据身份及抽样单位也需要随实验保存。正整数重采样次数只保证可执行，并不证明次数足以稳定估计尾部分位数；四次教学列表不能变成实用默认值。输入合法、标签一致和统计覆盖率成立是三项不同要求，后者还取决于数据生成、依赖、选择和重采样协议。本节为B实际补写的契约与伪代码，未做覆盖率模拟。
