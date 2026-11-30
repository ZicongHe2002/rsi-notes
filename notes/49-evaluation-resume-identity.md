# 评估失败后续跑，为什么不能用成功条数代替候选身份

评估档案可以只保存成功结果，但恢复时必须知道成功的是哪些候选。把“已经保存两条”解释为“前两个候选都已完成”，在中间出现失败后就可能漏评或重复评估。对自动生成代理的搜索，这会让候选与结果的对应关系变得不可靠。

## 固定ADAS恢复路径

固定`evaluate`函数按`current_idx`遍历原候选archive；只要`current_idx<len(eval_archive)`就跳过该索引。对一个要评估的候选，它先增加current_idx，再执行评估。发生异常时直接continue；只有成功时才将候选和test_fitness追加到eval_archive并保存。

用三个候选S0/S1/S2构造一次本地恢复过程，S0每次被调用都会抛出构造异常，S1与S2成功：

| 阶段 | 实际动作 | 保存结果的候选顺序 |
| --- | --- | --- |
| 首次idx=0 | S0失败，不追加 | 空 |
| 首次idx=1 | S1成功并保存 | S1 |
| 首次idx=2 | S2成功并保存 | S1，S2 |
| 重启idx=0、1 | 因结果长度为2而跳过 | S1，S2 |
| 重启idx=2 | 再评S2并追加 | S1，S2，S2 |

原函数本地桩调用记录为`S0,S1,S2,S2`。第二次运行没有重新调用S0，还重复保存了S2。若之后只按保存条数判断，结果长度达到3并不代表三个候选都成功评过。这是对异常分支的构造验证，不声称作者实际运行发生过该故障，也不据此否定论文数值。

## 两种索引必须分开

原archive的位置是候选索引，eval_archive的位置是成功事件索引；只有前缀中每次评估都成功、保存顺序也相同时，它们才碰巧相等。即使首次没有失败，原候选后来被编辑或重新排序，单凭结果长度也不能确认先前结果对应当前版本。

恢复应依据稳定候选标识和被评估代码版本，而非用列表长度推断身份。结果记录至少关联候选ID、代码摘要、评估协议与数据版本、成功或失败状态、尝试编号和错误原因。是否重试失败由显式策略决定；选择不重试也可以，但要保留失败状态，不能把它伪装成前缀成功。

## 评价统计仍需说明失败的地位

候选级评估失败与某道任务答错不是同一个事件。若整条候选没拿到可用分数，应记录缺失原因和后续动作；若按协议将失败视为最低分，也要明确这个映射。不能只展示成功候选，让读者误以为所有生成候选都被完整比较过。

练习：S0成功、S1失败、S2成功，首次保存`[S0,S2]`。在相同长度恢复规则下，下次会评谁？答案：跳过索引0和1，重评S2；S1仍未重试。稳定ID的已完成集合应包含S0/S2，而不是索引前缀0/1。

来源：ADAS固定提交`2702bee8fefda42255efc5be9f60e3bd3db96ae4`的[`_mmlu/search.py`，`evaluate`](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mmlu/search.py)。提取原函数，在临时目录内用三候选和构造异常核对两次运行与实际落盘JSON；未执行生成代码、模型、SDK或真实基准。Codex辅助整理。

## B补写：用稳定身份恢复的三阶段账本

本节另设S0首次评估异常、重试后能够成功，与上文每次都抛错的固定桩区分。设协议版本P同时标识数据快照、评价配置与结果解释；候选的稳定ID不随列表排序改变，代码摘要由实际代码字节计算。恢复键K=(candidate_id,code_hash,P)。保存按K索引的结果表，以及只追加的尝试事件；下面是串行执行的设计伪代码，不是对作者实现的修改：

```text
for candidate in current_archive:
    key = (candidate.id, hash(candidate.code), protocol_version)
    record = results.get(key)
    if record exists and record.status == SUCCESS:
        reuse record
        continue
    if record exists and record.status == FAILED and not retry_policy(record):
        retain explicit failure
        continue
    attempt = next_attempt_id(key)
    try:
        score = evaluate_exact_code(candidate.code, protocol_version)
        outcome = SUCCESS(score)
    except EvaluationError as error:
        outcome = FAILED(error)
    atomically_persist(append_attempt(key, attempt, outcome),
                       upsert_result(key, outcome))
```

这里的原子保存是设计要求：尝试事件和结果索引作为一个可恢复事务落盘。即使崩溃导致计算需重新执行，统计也按明确键选择当前结果，不把新增成功事件的条数当作新增候选数。

| 阶段 | S0 | S1 | S2 | 新评估调用数 |
| --- | --- | --- | --- | ---: |
| 初次，代码h0/h1/h2 | K0失败，保存原因 | K1成功 | K2成功 | 3 |
| 重启，代码和P不变，允许重试失败 | 仅K0重试并成功 | 复用K1 | 复用K2 | 1 |
| S1代码变为h1_new，P不变 | 复用K0 | 新键K1_new需评估，假设成功；旧K1保留为历史 | 复用K2 | 1 |

三阶段共5次尝试，其中1次失败、4次成功事件；当前候选仍只有S0、S1、S2三项。第三阶段视图只选择K0、K1_new、K2，旧K1不能继续评价新代码，也不能和K1_new同时计入当前三候选均值。S0是否重试取决于显式失败状态而非成功列表长度，S1/S2是否复用取决于完整键，因此不会因中间失败漏过S0，也不会为填满索引前缀重算S2。若协议P变化，同样形成新键并重新评价。此账本和伪代码为B实际补写的恢复设计，未运行生成候选、模型或基准。
