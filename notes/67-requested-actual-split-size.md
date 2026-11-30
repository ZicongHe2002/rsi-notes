# 配置了128道验证题，为什么实际分母仍需要回读

切片长度是请求上限，不是数据足够的证明。若文件行数不足，Python列表切片会静默变短；后面再重复列表，只会增加调用条目，不会补齐缺失的新题。

## 固定ADAS的切片与重复顺序

原evaluate_forward_fn读取并洗牌后，在搜索模式取 `examples[:valid_size] * n_repreat`；在测试模式取 `examples[valid_size:valid_size + test_size] * n_repreat`。这里保留原参数拼写n_repreat。切片先执行，列表重复后执行。

设洗牌后行数N，参数V、T、R为非负整数，则重复前两个切片的行数分别为min(N,V)与min(max(N-V,0),T)。当R>0时，这也是最终保留的不同原始行数，调用条目数再分别乘R；R=0时两边都为空。不同原始行也不自动代表不同语义题目或独立模板。

## 原切片的构造行ID账本

固定洗牌后的输入顺序为0至N-1，只执行原切片与worker数赋值，不加载数据、不调用代理：

| N | V | T | R | 验证条目 | 测试条目 |
| --- | --- | --- | --- | --- | --- |
| 5 | 4 | 4 | 1 | [0,1,2,3]，4条 | [4]，1条 |
| 5 | 4 | 4 | 3 | [0,1,2,3]重复3次，12条 | [4]重复3次，3条 |
| 3 | 4 | 4 | 1 | [0,1,2]，3条 | 空，0条 |
| 5 | 4 | 4 | 0 | 空，0条 | 空，0条 |

第二行不能报告为12道不同验证题和3道不同测试题；每个原始行的重复次数是3。正参数下两个切片的原始行ID没有交集，也不能单靠这个事实排除重复文本、相同模板或标签泄漏。

## 空集合会影响后续执行契约

在默认multiprocessing=True时，原worker上限是min(条目数,max_workers)。因此空测试集会得到0个worker，这不是一个可正常运行的ThreadPoolExecutor配置。本文实际核对了赋值结果0，没有启动执行器或把它写成作者真实故障记录。

运行前应明确：数据不足时拒绝、允许缩小并记录，还是采用另一份预定数据；三者不能在看到分数后随意切换。记录请求V/T/R、实际行ID、不同样本数、调用条目数和最终评分分母，才能判断两个实验是否比较同一目标。

参数校验还应拒绝不符合协议的负数，明确R是否必须正数。即便所有数量都合法，也仍需分别核对数据版本、模板分组和重复调用的不确定性；本篇没有用行数替代这些条件。

练习：5行数据、V=4、T=4、R=3，测试准确率的任务条目分母应直接写12吗？答案：不能；原切片只有1行测试题，重复后实际条目3，且不同原始行只有1。

来源：[ADAS固定提交2702bee的evaluate_forward_fn切片与worker赋值](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mmlu/search.py#L279)。Git blob核对，原AST与四组构造行ID实际执行；没有运行pandas、线程池、模型或基准。Codex辅助整理。

## B补写：同时预检验证与测试切分的两种政策

下列教学预检针对随后要运行验证和测试两阶段的计划。要求V/T/R为正整数且拒绝bool，原始行ID唯一。strict要求N至少V+T；allow_shrink允许切片缩小，但任何计划评价集为空都拒绝。无论通过与否都返回可切得行ID和条目数量供诊断，不表示这些评价已经执行。

```python
def preflight(row_ids, V, T, R, mode):
    if any(type(x) is not int or x <= 0 for x in (V,T,R)):
        raise ValueError('positive integer V/T/R required')
    if mode not in ('strict','allow_shrink'):
        raise ValueError('unknown policy')
    if len(set(row_ids)) != len(row_ids):
        raise ValueError('original row IDs must be unique')
    slices = {'validation':row_ids[:V], 'test':row_ids[V:V+T]}
    details = {name:{'row_ids':ids,'distinct_original_rows':len(ids),'entries':len(ids)*R}
               for name,ids in slices.items()}
    reason = None
    if mode == 'strict' and len(row_ids) < V+T:
        reason = 'INSUFFICIENT_ROWS'
    elif any(not ids for ids in slices.values()):
        reason = 'EMPTY_EVALUATION_SET'
    return {'mode':mode,'accepted':reason is None,'reason':reason,
            'requested':{'V':V,'T':T,'R':R},'actual':details}
```

| N/V/T/R | 政策 | 请求不同原始行V/T及请求条目VR/TR | 可切得不同原始行V/T | 可产生条目V/T | 判定 |
| --- | --- | --- | --- | --- | --- |
| 5/4/4/3 | strict | 4/4；12/12 | 4/1 | 12/3 | 拒绝：N不足8 |
| 5/4/4/3 | allow_shrink | 4/4；12/12 | 4/1 | 12/3 | 通过，明确缩小 |
| 3/4/4/1 | strict | 4/4；4/4 | 3/0 | 3/0 | 拒绝：N不足8 |
| 3/4/4/1 | allow_shrink | 4/4；4/4 | 3/0 | 3/0 | 拒绝：测试集为空 |

B实际核对这四行。N=5时保存验证原ID[0,1,2,3]和测试原ID[4]，重复次数R=3独立记录；N=3时验证为[0,1,2]、测试为空。拒绝后不启动评价，不能把表中的可产生条目当成已经发生的模型调用数。

原始行ID在数据快照中定位记录，仍不保证文本、语义题目或模板不同，也不证明重复调用独立。若任务只计划验证阶段，可以另定义只预检该阶段的协议，不能在看到分数后临时改用较宽松规则。这里没有加载真实数据、运行线程池或调用模型。
