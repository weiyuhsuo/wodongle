# wodongle（我懂了）

一个基于认知心理学与教育心理学研究的概念学习 Agent Skill，让大模型解释难懂的技术概念时「不用公式、不编幼稚故事、保留完整逻辑」。

平时拿 AI 学一个难概念，经常卡在两头：不加要求时，模型直接甩满屏公式和术语，根本看不进去；你喊一句「说人话」，它又开始编相亲、微信群修电脑、金鱼脑这类故事，听着热闹，但核心逻辑被讲漏甚至讲错了。想靠多轮追问磨出一个靠谱解释，又非常耗时间。

`wodongle` 结合了认知科学与技术写作中的三份一手标准，把人类真正学懂一个难概念的流程固化成可直接调用的 Skill：

1. 具体性渐退（Concreteness Fading），出自 Fyfe 等人（2014，*Educational Psychology Review*）的系统综述。先拿一个真实最小例子建立直觉，再逐步剥离表面细节，收束到核心机制，并讲清「去掉这个设计会出什么问题」。
2. 结构映射与类比失效边界，出自 Dedre Gentner（1983，*Cognitive Science*）的结构映射理论与 Shawn M. Glynn（1991）的类比教学模型（Teaching-With-Analogies）。允许使用 1 个贴近日常的类比，但必须对齐内部因果关系，并且明文标出「这个类比在哪一步不成立」，防止把人带偏。
3. 航空维修手册式表达（ASD-STE100 中文化）。不堆复杂数学公式，保留 `token`、`softmax`、`Attention` 等业内通用英文术语不硬翻，优先用「主语 + 具体动作 + 结果」的短句。

## 安装与用法

支持 Claude Code、Codex、Cursor、Antigravity 等 Agent 工具一键安装：

```bash
npx skills add weiyuhsuo/wodongle
```

也可以直接把仓库里的 [`SKILL.md`](./SKILL.md)（或 [`skills/wodongle/SKILL.md`](./skills/wodongle/SKILL.md)）复制到你的技能目录。这个 Skill 同时支持两种触发方式：

1. 第一轮直接提问（推荐，不用先挨一遍晦涩首答）。直接发 `/wodongle 解释一下 Transformer 里的 Q、K、V 矩阵`，或者直接说「用 `wodongle` 给我讲清 KV Cache」。
2. 聊到一半听不懂救场。AI 刚讲了一段太抽象的话，直接发 `/wodongle`，它会自动把上一条回复按同一套流程重讲一遍。
3. 和一问一答工具互补。先用 `wodongle` 一次拿到逻辑完整的全面解释，省掉前面反复拉扯的时间；如果还想彻底吃透，下一轮再接着追问或开 `/grill-me` 让 AI 反向考你。

如果项目里有 `GLOSSARY.md` 或术语表，模型会优先沿用里面的词。

## 三模型实测对比

测试问题是一句很常见、但很多人一直似懂非懂的短问：

> **Transformer 里的 Q、K、V 矩阵分别是什么东西？**

在统一 `medium` 推理档位下，让三款主流模型各生成一份默认首答，再基于同一份首答对比「直接喊说人话」与 `wodongle`：

<table>
  <thead>
    <tr>
      <th>模型</th>
      <th>方式</th>
      <th align="center">复杂公式</th>
      <th>类比与失效边界</th>
      <th>真例子与设计理由</th>
      <th>核心逻辑是否完整</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3"><b>GPT-6.3-Astra</b></td>
      <td>默认首答</td>
      <td align="center">有</td>
      <td>图书馆类比，未标边界</td>
      <td>有例句与分工说明，偏抽象</td>
      <td>逻辑完整，但新手门槛高</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">无</td>
      <td>微信群修电脑，未标取值边界</td>
      <td>停在「重点关注」，没走完计算</td>
      <td>漏掉三组投影、缩放、softmax 和多个 V 相加</td>
    </tr>
    <tr>
      <td><b><code>wodongle</code></b></td>
      <td align="center"><b>无</b></td>
      <td><b>文档检索，明确标出「选一篇」与「混合多项」的失效边界</b></td>
      <td><b>用「小明说他很饿」四项逐个乘权重再相加，讲清为何分设三矩阵</b></td>
      <td><b>步骤完整，保留 <code>token</code> 等术语，主流程无硬错</b></td>
    </tr>
    <tr>
      <td rowspan="3"><b>Claude Opus 5.5</b></td>
      <td>默认首答</td>
      <td align="center">有</td>
      <td>图书馆类比，未标边界</td>
      <td>有例句，偏公式推导</td>
      <td>公式完整，文字把相似度直接当权重</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">无</td>
      <td>开会与招聘，未标边界</td>
      <td>定性描述，没演示乘加</td>
      <td>易混淆参数矩阵与输出，漏掉点积、缩放和 softmax</td>
    </tr>
    <tr>
      <td><b><code>wodongle</code></b></td>
      <td align="center"><b>无</b></td>
      <td><b>图书馆，明确标出「混合」「标签来源」「双重角色」三处边界</b></td>
      <td><b>用猫的例句列四项再乘加，讲清分工</b></td>
      <td><b>核心步骤完整，保留 <code>token</code>（示意表数字小有不自洽）</b></td>
    </tr>
    <tr>
      <td rowspan="3"><b>Gemini 4 Carbon</b></td>
      <td>默认首答</td>
      <td align="center">有</td>
      <td>检索类比，未标边界</td>
      <td>只提关系，未跑完整流程</td>
      <td>公式全，误把原始分数对称推到权重</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">无</td>
      <td>派对相亲，偏低幼且未标边界</td>
      <td>只取最高一项，未演示求和</td>
      <td>漏投影与归一化，错称共用向量就「只能关注自己」</td>
    </tr>
    <tr>
      <td><b><code>wodongle</code></b></td>
      <td align="center"><b>无</b></td>
      <td><b>资料库，明确标出「混合」与「动态投影」两处边界</b></td>
      <td><b>用杯子例句演示六项相加，讲清方向性</b></td>
      <td><b>双向可见下步骤完整，修正「只能看自己」错误</b></td>
    </tr>
  </tbody>
</table>

### 一组原话看清三步差别（GPT-6.3-Astra）

- **默认首答（太像教科书）**：
  > 根据注意力权重，对所有 token 的 V 进行加权求和。
- **直接喊「说人话」（漏掉核心计算）**：
  > 你只需要记住一句话：拿着 Q 去找匹配的 K，找到之后，取出对应的 V。
- **使用 `wodongle`（真例子 + 无公式 + 不丢逻辑）**：
  > 模型分别取出：
  > - 「小」的 V，乘以 40%。
  > - 「明」的 V，乘以 45%。
  > - 「说」的 V，乘以 5%。
  > - 「他」的 V，乘以 10%。
  >
  > 然后，把这四串数字按位置加起来。得到的新数字串，就是这个注意力头为「他」算出的结果。

在 **Gemini 4 Carbon** 上，直接喊「说人话」会为了圆相亲比喻说出「`「它」字只能关注「它」字，「吃」字只能关注「吃」字`」的错误结论；换用 `wodongle` 后，既去掉了相亲故事、修正了这个错误，也主动标出了资料库类比在「混合输出」和「动态投影」两处的失效边界。

## 参考文献与致谢

- Fyfe, E. R., McNeil, N. M., Son, J. Y., & Goldstone, R. L. (2014). Concreteness fading in mathematics and science instruction: A systematic review. *Educational Psychology Review*, 26(1), 9–25.
- Gentner, D. (1983). Structure-mapping: A theoretical framework for analogy. *Cognitive Science*, 7(2), 155–170.
- Glynn, S. M. (1991). Explaining science concepts: A Teaching-with-Analogies Model. In S. M. Glynn, R. H. Yeany, & B. K. Britton (Eds.), *The Psychology of Learning Science* (pp. 219–240). Erlbaum.
- 最初灵感来自 Matt Pocock 开源的 [`mattpocock/skills`](https://github.com/mattpocock/skills)（`/wait-what`）。本仓库采用 MIT 协议开源，欢迎按自己的学习习惯自由修改。
