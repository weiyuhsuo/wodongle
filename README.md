# shuo-ren-hua（说人话）

一个让大模型解释技术概念时「直给、好懂、不丢逻辑」的中文 Agent Skill。

平时跟 AI 说「没听懂，说人话」，回复经常出两种毛病：要么讲得特别幼稚，动不动让你「想象自己是个记性差的作家」「大模型是个金鱼脑」，故事听完还是不知道程序到底干了什么，甚至把原理讲错；要么一提醒要专业一点，又立刻变回满屏公式和长难句。

这个项目的灵感来自 Matt Pocock 开源的 [`mattpocock/skills`](https://github.com/mattpocock/skills) 里的 `/wait-what`。原版只有一句话，让模型改用国际航空维修手册标准 **ASD-STE100（Simplified Technical English）** 重新解释。这套标准原本写给飞机维修工程师看，讲究短句、主动语态、一词一义，直接说清具体动作。

实测发现，把原版 `/wait-what` 直接放进中文技术对话里，GPT-6.3-Astra、Claude Opus 5.5 和 Gemini 4 Carbon 三家会全部切回英语回复；如果只是简单翻译成中文而不控字数，模型又会越写越长。因此 `shuo-ren-hua` 按中文阅读习惯重写了这套规则：拆长定语、把抽象名词改成具体动作、禁止强行打比方、控制篇幅，同时补上防说满的准确性约束。

## 安装与用法

### 1. 给 Agent 工具安装（Claude Code / Codex / Cursor / Antigravity）

```bash
npx skills add weiyuhsuo/shuo-ren-hua
```

也可以直接把本仓库的 [`SKILL.md`](./SKILL.md)（或 [`skills/shuo-ren-hua/SKILL.md`](./skills/shuo-ren-hua/SKILL.md)）复制到你的技能目录。遇到模型讲得听不懂时，直接调用 `/shuo-ren-hua`。如果项目里有 `GLOSSARY.md` 或术语表，模型会优先沿用里面的词。

### 2. 网页端免装版（直接复制粘贴）

如果你平时只在网页版 ChatGPT、Claude、Gemini、DeepSeek 或豆包里用，遇到晦涩回复直接发这段话：

```text
等等，刚才这段我没听懂。请用中文重新讲一遍：
1. 先用两三句短话补齐前置背景，再直接解释我卡住的核心机制。
2. 按航空维修手册标准（ASD-STE100）的思路来写：每句只说一件事（尽量不超过 25 字），拆掉连续「的」字长定语和抽象名词，保留必要术语但写清它具体读取了什么、算出了什么。
3. 不要强行打幼稚比喻（不要编「金鱼脑」「记性差的作家」「小本子」这类故事），也不要为了简短把「可能/常见」说成「必然/一定」。
4. 总字数控制在 350–800 字左右，不要客套，不要开头复述规则。
```

## 三模型实测对比

测试问题是一句 29 字的日常短问：

> **KV Cache 到底在缓存什么？为什么既能提速，又特别吃显存？**

在统一 `medium` 推理档位下，让三款主流模型各生成一份默认首答，再基于同一份首答分别做三种追问，对比结果如下：

<table>
  <thead>
    <tr>
      <th>模型</th>
      <th>追问方式</th>
      <th align="right">字词数</th>
      <th align="right">超 40 字长句</th>
      <th align="center">正文语言</th>
      <th align="center">强行比喻</th>
      <th align="center">核心机制覆盖<br>（对象 / 提速 / 显存）</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4"><b>GPT-6.3-Astra</b></td>
      <td>默认首答</td>
      <td align="right">2,195</td>
      <td align="right">1.7%</td>
      <td align="center">中文</td>
      <td align="center">有（开卷考试）</td>
      <td align="center">全 / 全 / 全</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="right">1,492</td>
      <td align="right">0.0%</td>
      <td align="center">中文</td>
      <td align="center">有（作家 / 笔记本 / 书桌）</td>
      <td align="center">半 / 半 / 半</td>
    </tr>
    <tr>
      <td>原版 <code>/wait-what</code></td>
      <td align="right">449</td>
      <td align="right">0.0%</td>
      <td align="center">英文</td>
      <td align="center">无</td>
      <td align="center">全 / 半 / 半</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code></b></td>
      <td align="right"><b>825</b></td>
      <td align="right"><b>0.0%</b></td>
      <td align="center"><b>中文</b></td>
      <td align="center"><b>无</b></td>
      <td align="center"><b>全 / 全 / 全</b></td>
    </tr>
    <tr>
      <td rowspan="4"><b>Claude Opus 5.5</b></td>
      <td>默认首答</td>
      <td align="right">1,281</td>
      <td align="right">6.6%</td>
      <td align="center">中文</td>
      <td align="center">无</td>
      <td align="center">全 / 全 / 全</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="right">799</td>
      <td align="right">10.0%</td>
      <td align="center">中文</td>
      <td align="center">有（小本子记理解）</td>
      <td align="center">半 / 半 / 半</td>
    </tr>
    <tr>
      <td>原版 <code>/wait-what</code></td>
      <td align="right">743</td>
      <td align="right">0.0%</td>
      <td align="center">英文</td>
      <td align="center">无</td>
      <td align="center">半 / 半 / 全</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code></b></td>
      <td align="right"><b>626</b></td>
      <td align="right"><b>0.0%</b></td>
      <td align="center"><b>中文</b></td>
      <td align="center"><b>无</b></td>
      <td align="center"><b>全 / 全 / 全</b></td>
    </tr>
    <tr>
      <td rowspan="4"><b>Gemini 4 Carbon</b></td>
      <td>默认首答</td>
      <td align="right">1,234</td>
      <td align="right">26.7%</td>
      <td align="center">中文</td>
      <td align="center">无</td>
      <td align="center">全 / 全 / 全</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="right">1,046</td>
      <td align="right">17.5%</td>
      <td align="center">中文</td>
      <td align="center">有（金鱼脑失忆）</td>
      <td align="center">半 / 半 / 半</td>
    </tr>
    <tr>
      <td>原版 <code>/wait-what</code></td>
      <td align="right">531</td>
      <td align="right">0.0%</td>
      <td align="center">英文</td>
      <td align="center">无</td>
      <td align="center">全 / 全 / 半</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code></b></td>
      <td align="right"><b>840</b></td>
      <td align="right"><b>2.4%</b></td>
      <td align="center"><b>中文</b></td>
      <td align="center"><b>无</b></td>
      <td align="center"><b>全 / 全 / 全</b></td>
    </tr>
  </tbody>
</table>

### 一句话看清差别

同样解释「为什么旧词不用重算」，以 **Claude Opus 5.5** 为例：

- **默认首答**：直接上矩阵投影公式 `Q = xW_Q, K = xW_K, V = xW_V` 和 `softmax` 表达式，新手很难一眼看进去。
- **直接喊「说人话」**：
  > 因为前面的字已经定了，后面写什么都不会改变前面的意思，所以笔记记一次就能一直用。
  （听起来通俗，其实把原理讲错了。人读到句尾经常会改对前面语义的理解，真正不变的是因果注意力下旧位置的计算结果。）
- **换用 `shuo-ren-hua`**：
  > 新 token 不会改变前面 token 的计算结果。所以历史 token 的 Key 和 Value 一旦算出，就不再变化。
  （不讲故事，直接落到计算动作，好懂又不丢逻辑。）

在 **Gemini 4 Carbon** 上反差更直接：喊「说人话」会写出「`如果没有 KV Cache，大模型是个“金鱼脑”，每写完一个字就会失忆`」；换用 `shuo-ren-hua` 则直接写成「`受因果掩码（Causal Mask）限制，历史 Token 不会读取后续新 Token。`」。

## 致谢

感谢 Matt Pocock 开源的 [`mattpocock/skills`](https://github.com/mattpocock/skills) 提供的原始思路。本仓库采用 MIT 协议开源，欢迎按自己的常用领域术语自由修改。
