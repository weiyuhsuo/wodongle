# shuo-ren-hua（说人话）

一个让大模型解释技术概念时「直给、好懂、不丢逻辑」的中文 Agent Skill。

平时跟 AI 说「没听懂，说人话」，它往往会讲得特别幼稚，动不动拿「相亲」「微信群修电脑」「小本子」打比方。喜欢听比喻的人可能觉得顺耳，但真正的问题在于：为了强行通俗，模型经常把核心计算逻辑讲漏，甚至直接讲错，让你学到一个错误的概念。

这个项目的灵感来自 Matt Pocock 开源的 [`mattpocock/skills`](https://github.com/mattpocock/skills) 里的 `/wait-what`。原版只有一句话，让模型改用国际航空维修手册标准 **ASD-STE100（Simplified Technical English）** 重新解释。这套标准原本写给飞机维修工程师看，讲究短句、主动语态、一词一义，直接把具体操作说清楚。

实测发现，把原版 `/wait-what` 直接放进中文技术对话里，GPT-6.3-Astra、Claude Opus 5.5 和 Gemini 4 Carbon 三家会全部切回英语回复。`shuo-ren-hua` 按中文阅读习惯重写了这套规则：拆长定语、把抽象名词改成具体动作、禁止强行打比方、控篇幅，方便你真正学懂概念，同时不丢关键逻辑。

## 安装与用法

### 1. 给 Agent 工具安装（Claude Code / Codex / Cursor / Antigravity）

```bash
npx skills add weiyuhsuo/shuo-ren-hua
```

也可以直接把本仓库里的 [`SKILL.md`](./SKILL.md)（或 [`skills/shuo-ren-hua/SKILL.md`](./skills/shuo-ren-hua/SKILL.md)）复制到你的技能目录。遇到模型讲得听不懂时，直接调用 `/shuo-ren-hua`。如果项目里有 `GLOSSARY.md` 或术语表，模型会优先沿用里面的词。

### 2. 网页端免装版（直接复制粘贴）

如果你平时只在网页版 ChatGPT、Claude、Gemini、DeepSeek 或豆包里用，遇到晦涩回复直接发这段话：

```text
等等，刚才这段我没听懂。请用中文重新讲一遍：
1. 先用两三句短话补齐前置背景，再直接解释我卡住的核心机制。
2. 按航空维修手册标准（ASD-STE100）的思路来写：每句只说一件事（尽量不超过 25 字），拆掉连续「的」字长定语和抽象名词，保留必要术语但写清它具体读取了什么、算出了什么。
3. 不要强行打幼稚比喻（不要编「相亲」「小本子」「修电脑」这类故事），也不要为了简短把「可能/常见」说成「必然/一定」。
4. 总字数控制在 350–800 字左右，不要客套，不要开头复述规则。
```

## 三模型实测对比

测试问题是一句很常见、但很多人一直似懂非懂的短问：

> **Transformer 里的 Q、K、V 矩阵分别是什么东西？**

在统一 `medium` 推理档位下，让三款主流模型各生成一份默认首答，再基于同一份首答分别做三种追问，对比如下：

<table>
  <thead>
    <tr>
      <th>模型</th>
      <th>追问方式</th>
      <th align="right">字数</th>
      <th align="right">超 40 字长句</th>
      <th>实际表现</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4"><b>GPT-6.3-Astra</b></td>
      <td>默认首答</td>
      <td align="right">905</td>
      <td align="right">2.5%</td>
      <td>公式和矩阵维度完整，新手阅读门槛高</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="right">654</td>
      <td align="right">0%</td>
      <td>讲「微信群修电脑」，漏掉权重矩阵和「多个 V 加权相加」，听着像直接查表取出</td>
    </tr>
    <tr>
      <td>原版 <code>/wait-what</code></td>
      <td align="right">313 词</td>
      <td align="right">0%</td>
      <td>直接切成英文回答</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code></b></td>
      <td align="right"><b>617</b></td>
      <td align="right"><b>0%</b></td>
      <td><b>中文直给，无多余比喻，从参数矩阵到四步计算全部讲清</b></td>
    </tr>
    <tr>
      <td rowspan="4"><b>Claude Opus 5.5</b></td>
      <td>默认首答</td>
      <td align="right">757</td>
      <td align="right">0%</td>
      <td>偏公式推导，夹带图书馆类比</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="right">652</td>
      <td align="right">2.6%</td>
      <td>讲「开会 + 转换机器」，省掉核心计算步骤，容易把参数矩阵和算出的结果混在一起</td>
    </tr>
    <tr>
      <td>原版 <code>/wait-what</code></td>
      <td align="right">542 词</td>
      <td align="right">0%</td>
      <td>直接切成英文回答</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code></b></td>
      <td align="right"><b>615</b></td>
      <td align="right"><b>0%</b></td>
      <td><b>中文直给，无多余比喻，点积 / 缩放 / softmax / 加权求和全保留</b></td>
    </tr>
    <tr>
      <td rowspan="4"><b>Gemini 4 Carbon</b></td>
      <td>默认首答</td>
      <td align="right">645</td>
      <td align="right">18.5%</td>
      <td>长难句最多，偏教材写法</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="right">722</td>
      <td align="right">7.7%</td>
      <td>讲「派对相亲」，直接讲错原理（错称共用向量就「只能关注自己」）</td>
    </tr>
    <tr>
      <td>原版 <code>/wait-what</code></td>
      <td align="right">424 词</td>
      <td align="right">0%</td>
      <td>直接切成英文回答</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code></b></td>
      <td align="right"><b>762</b></td>
      <td align="right"><b>0%</b></td>
      <td><b>中文直给，长难句清零，修正了「只能看自己」的错误，四步计算完整</b></td>
    </tr>
  </tbody>
</table>

### 两句原话看清差别

**1. 漏掉关键步骤（GPT-6.3-Astra）**

- **默认首答**：`根据注意力权重，对所有 token 的 V 进行加权求和。`
- **直接喊「说人话」**：`拿着 Q 去找匹配的 K，找到之后，取出对应的 V。`（停在「取出」，把「按权重把所有 V 加起来」讲丢了）
- **换用 `shuo-ren-hua`**：`模型把每个词元的 V 向量乘以对应权重，再把结果相加。`

**2. 直接把概念讲错（Gemini 4 Carbon）**

- **默认首答**：`分离 W_Q 和 W_K 可以建模这种有向关系。`
- **直接喊「说人话」**：`「它」字只能关注「它」字，「吃」字只能关注「吃」字。`（数学上不对，共用向量也会给不同词打出非零分数，只是方向对称）
- **换用 `shuo-ren-hua`**：`若直接用原始词向量做点积，A 对 B 与 B 对 A 的匹配分数必定相等。`

## 致谢

感谢 Matt Pocock 开源的 [`mattpocock/skills`](https://github.com/mattpocock/skills) 提供的原始思路。本仓库采用 MIT 协议开源，欢迎按自己的常用领域术语自由修改。
