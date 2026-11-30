# 四位随机ID，为什么不能保证代理身份唯一

随机字符串可以降低重名概率，但没有冲突检测就不等于唯一身份。若系统还把这段字符串用于标注“这是你自己说的”，碰撞会影响消息归属，而不只是日志看起来相似。

## 固定ADAS中的身份字符串

utils.random_id默认从大小写字母和数字中抽4个字符，共62⁴=14,776,336种。LLMAgentBase初始化将它保存为id，__repr__返回agent_name加id。generate_prompt若发现输入Info.author等于自己的repr，会追加 `(yourself)` 标记。原位置没有维护已用ID集合。

因此要区分ID碰撞和完整身份字符串碰撞：两个不同agent_name即使ID相同，repr仍不同；下面的归属问题要求名字也相同。

## 独立均匀假设下的碰撞概率

同名的n个实例若各自独立均匀生成四位ID，令M=62⁴。第i+1个ID避开此前i个不同值的概率为1-i/M，所以：

$$P(至少一次碰撞)=1-\prod_{i=0}^{n-1}(1-i/M),\quad n\le M.$$

| 同名实例数n | 至少一次ID碰撞的概率 |
| --- | --- |
| 100 | .00033494，约.03349% |
| 1,000 | .03323981，约3.324% |
| 5,000 | .57081766，约57.08% |

这是生日问题的理论分布，使用60位Decimal乘积和log1p/expm1形式交叉核对，不是实际运行5000个代理的观测频率。n=0或1时碰撞概率为0；2≤n≤M时概率严格大于0；n>M时必有碰撞。

## 重置同一随机流还会打破独立假设

本地先random.seed(0)，创建名为solver的实例；再重置相同种子，创建第二个solver。原random_id与原类得到两个不同对象，repr却都是 `solver 0UAq`。将第二个的Info交给第一个，原generate_prompt实际附上了yourself标记。

这个确定性构造说明，不能把表中独立均匀概率无条件用于有重置或共享状态的流程；它不是作者实验中碰撞频率的估计，也不意味着身份标记本身构成权限系统。

若要求同一运行内严格不重复，可以使用受控的递增身份或注册并检查碰撞的分配器；跨运行还需要运行命名空间。消息应保存明确的运行/实例身份，把可读名字作为展示字段。仅把随机串加长能降概率，但不能替代唯一性不变量及状态协议。

练习：两个实例的ID相同、agent_name分别为critic和solver，原repr一定相同吗？答案：不同；应按真正被比较的完整身份定义冲突，不能混淆ID空间与带名字的消息归属键。

来源：[ADAS固定提交2702bee的random_id](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mmlu/utils.py#L25)、[原类与提示词归属比较](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mmlu/search.py#L69)。两文件Git blob已核对，AST原函数、本地两次种子重置与概率算术实际执行，未调用模型或基准。Codex辅助整理。

## B补写：单进程运行内的单调身份分配器

下面使用itertools.count。前提是每个run_id在这个运行内只对应一个权威分配器实例，所有分配按单进程串行调用；run_id由外部运行管理者分配并保证不同运行使用不同值。

```python
class InstanceAllocator:
    def __init__(self, run_id):
        if not isinstance(run_id, str) or not run_id:
            raise ValueError('run_id required')
        self.run_id = run_id
        self.sequence = itertools.count(1)

    def allocate(self, agent_name):
        return {'key': (self.run_id, next(self.sequence)), 'agent_name': agent_name}

def authored_by_self(message, recipient):
    return message['author_key'] == recipient['key']
```

B实际分配同名solver三次：第一个运行得到(run-A,1)和(run-A,2)，第二个运行得到(run-B,1)。三个完整键不同；第二个solver发出的消息对第一个solver的authored_by_self为False，对第二个为True，即使展示名都叫solver也不改变比较结果。

不重复性来自单一分配器每次递增实例序号，不来自可读名字或概率。删除run_id只比较序号1，会混淆两个运行；反过来，在同一个run_id下再创建一个从1开始的分配器，也会产生重复，因此不能忽略单一权威分配器这一前提。消息应显式存author_key及独立的展示名，不能把拼接后的描述字符串当作唯一身份。

跨进程并发分配需要额外协调，例如事务序列或集中分配；进程重启必须持久化序号高水位或换新运行命名空间。本文没有实现这些机制，不宣称分布式唯一或身份认证保证。B还以60位Decimal乘积与稳定对数形式重新核对原稿100/1000/5000实例的理论碰撞概率，数值一致；未运行模型、真实代理批次或并发实验。
