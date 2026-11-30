# 评价协议改变后，已有fitness为什么不能直接复用

一个分数字段只记录了某次评价的结果，不天然证明它仍适用于当前协议。代码没有改变，但数据版本、切分种子、评分解析或模型服务改变时，旧fitness可能回答的是另一个问题。缓存命中条件需要包含评价身份，而不只是“字段已经存在”。

## 固定ADAS初始化路径

原search读取已有archive，遍历其中每个solution；若存在fitness键，立即continue。这个位置不比对当前数据文件、shuffle_seed或评分协议，也不检查fitness的类型和状态。没有该键时才调用evaluate_forward_fn并写入结果。

下面只隔离这段初始化逻辑。令n_generation=0以避免进入候选生成，候选代码固定；评价函数是明确的本地桩：协议P0返回[1,1]，P1返回[0,0]，区间函数也替换为记录均值的文本桩。没有用这些值冒充模型表现。

| 操作 | 当前数据/种子 | 是否调用评价桩 | archive中的fitness |
| --- | --- | --- | --- |
| 首次运行，无缓存 | dataset-v1 / 0 | 是，返回[1,1] | mean=1.0 |
| 更改参数后复用同一archive | dataset-v2 / 1 | 否 | 仍是mean=1.0 |
| 删除fitness键再运行 | dataset-v2 / 1 | 是，返回[0,0] | mean=0.0 |

前两行并不证明真实换数据后准确率会由1变0；它们证明原缓存路径完全没有重新评价。删除键后的第三行用于确认P1会走到另一条实际评价路径。另将已有fitness设为None或空字符串，原位置也因键存在而跳过，不会自动视为待评价。

## 结果身份需要覆盖产生它的条件

可将缓存键定义为候选内容摘要与规范化评价协议摘要的组合，并把结果状态分开保存。协议至少说明数据内容版本及切分、题目和重复权重、解析/判分规则、模型与提示参数，以及所需的随机状态和重置协议。只哈希文件路径不能识别原地修改的数据；只记录种子也不能证明完整复现。

在使用前检查代码和协议键一致、结果状态为成功、必需原始计数存在；缓存不匹配时保留旧结果作为旧协议证据，另建新结果，而不是静默覆盖历史。内容摘要可以识别所记录对象，但没有记录的服务端变化仍可能影响执行，不能把一个hash称为全部环境相同的证明。

这里和“调试后代码与旧分数错配”是两个失效入口：本例候选代码不变，变化的是评价协议；另一种是代码被替换、结果没有更新，见尚待协作的[版本谱系PR](https://github.com/ZicongHe2002/rsi-notes/pull/56)。两者都需要让结果明确关联产生它的条件，但修复缓存入口不能替代检查调试循环的入档条件。

练习：两个评价用相同路径dataset.csv、相同种子，但文件内容已经更新，是否可以只凭这两个字段命中缓存？答案：不能；至少还需识别实际数据内容及其余评价条件。是否选择复用旧结果是显式策略，不能把旧协议成绩称为当前重新评价。

来源：[ADAS固定提交2702bee，search读取archive与初始化评价](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mmlu/search.py#L146)。已核对Git blob `00f46e0c8feda7e1acf022bea0ac706499d198ef`，AST提取原search，以临时JSON和合成评价桩核对调用次数及落盘值，未运行模型、SDK或真实数据评价。Codex辅助整理。

## B补写：内容键与成功状态分别验证

以下最小教学实现使用hashlib与json。约定code_bytes/data_bytes为实际UTF-8等编码后的字节，protocol为已通过固定schema验证、键均为字符串的JSON对象，包含split、parser、model等配置。排序键只消除对象键书写顺序；数组次序、数值表示与schema版本仍属于该协议，不能把这段代码称为跨语言通用JSON规范化标准。

```python
def cache_key(code_bytes, data_bytes, protocol):
    canonical = json.dumps(protocol, sort_keys=True, separators=(',',':'),
                           ensure_ascii=False, allow_nan=False).encode('utf-8')
    digest = lambda value: hashlib.sha256(value).hexdigest()
    return (digest(code_bytes), digest(data_bytes), digest(canonical))

def reusable(record, expected_key):
    if not isinstance(record, dict) or record.get('key') != expected_key:
        return False
    if record.get('result_status') != 'SUCCESS':
        return False
    result = record.get('result')
    if not isinstance(result, dict):
        return False
    c, n = result.get('correct'), result.get('total')
    return type(c) is int and type(n) is int and n > 0 and 0 <= c <= n
```

设protocol含split={seed:0,size:2}、parser='strict-v1'、model={id:'local-demo',temperature:0.0}。代码和数据分别为字节串code-v1、data-v1，键由三份SHA-256摘要组成：代码内容、数据内容、规范化协议；result_status独立放在结果记录中，不因键匹配就默认成功。

| 本地构造变化 | 实际核对 |
| --- | --- |
| 仅重排顶层及嵌套JSON对象键 | 生成完全相同的键 |
| 数据字节data-v1变为data-v2，其他不变 | 数据摘要及最终键不同 |
| 匹配键、SUCCESS，但result=None | reusable=False |
| 匹配键、SUCCESS，result含correct=2,total=2 | reusable=True |
| 同样计数但状态FAILED | reusable=False |

B实际运行这些断言。该示例把结果契约限定为非空任务集的二元正确计数，不复用None、无效计数或失败状态；实际区间、逐题记录及完整性验证可在独立schema中扩展。命中成功缓存表示按记录的身份复用历史结果，不表示本轮重新评价，更不保证外部服务没有未记录变化。若模型服务版本、提示内容、解析器、切分或状态协议改变，应更新对应协议记录；没有记录的环境变化无法由hash自行发现。旧键结果保留为历史，不静默重贴为新协议成绩。未调用模型、SDK或真实基准；原文链接的版本谱系#56已完成协作合并。
