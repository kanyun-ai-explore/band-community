<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.svg">
    <img alt="Band Community" src=".github/assets/hero-light.svg" width="100%">
  </picture>
</p>

<h1 align="center">Band Community</h1>

<p align="center">
  Band 是在 AI 产出的交付物上做团队协作的平台。<br>
  这里是 Band 的公开入口：提反馈、找文档、了解各个开源仓库。
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@kanyun-ai-infra/band-plugin-sdk"><img alt="plugin-sdk" src="https://img.shields.io/npm/v/@kanyun-ai-infra/band-plugin-sdk?label=plugin-sdk"></a>
  <a href="https://www.npmjs.com/package/@kanyun-ai-infra/band-cli"><img alt="band-cli" src="https://img.shields.io/npm/v/@kanyun-ai-infra/band-cli?label=band-cli"></a>
  <a href="https://www.npmjs.com/package/band-design"><img alt="band-design" src="https://img.shields.io/npm/v/band-design?label=band-design"></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-Apache--2.0-blue"></a>
</p>

<p align="center">
  <a href="https://kanyun-ai-explore.github.io/band/"><b>了解 Band</b></a> ·
  <a href="#提交反馈">提交反馈</a> ·
  <a href="https://github.com/kanyun-ai-explore/band-official-plugins">写插件</a> ·
  <a href="https://kanyun-ai-explore.github.io/band-design/">设计规范</a> ·
  <a href="CHANGELOG.md">更新记录</a> ·
  <a href="SECURITY.md">安全报告</a>
</p>

> **English.** Band is a collaboration platform for work that AI produces: teams comment directly on a draft, hand the changes to an AI agent, and review, approve and ship the next version together. This repository is Band's public front door. Use it to report bugs, suggest features, ask about plugins and workshops, or report a vulnerability privately. Source code lives in the open-source repositories listed below. Public `band-*` repositories do not accept external pull requests; please share feedback via Issues here. Most content is written in Chinese; issues in English are welcome.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/shot-project-dark.png">
  <img alt="Band 项目页：左侧导航与流程，中间三份候选主视觉，右侧成员的意见、Rondo 的回复与正在跑的回合" src=".github/assets/shot-project-light.png" width="100%">
</picture>

<sub>宣传视频工坊的一个项目：流程走到「主视觉」阶段，三版候选并排；成员在候选上提意见，Rondo 改出新一版，等提意见的人确认。</sub>

## Band 是什么

AI 能很快做出一稿，难的是团队怎么一起把它改到能交付。Band 把这件事做成一套固定的来回：

- **意见挂在内容上**：在文档的一段话、图片的一块区域、视频的一个时间点上直接提意见，不用另开文档描述「第几页第几行」。
- **交给 AI 修改**：把一条或几条意见交给 Agent，它改出新版本，并在每条意见下附上回执：改了什么、改在哪一版。
- **每一版都留着**：版本按内容记录，随时回看、并排对比；意见跟着内容走，新版本里同一处仍能接住。
- **流程由工坊定义**：一类工作分几个阶段、谁来批准、产物长什么样，写在工坊里；界面由插件拼成，都可以自己写。

## 从这里开始

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>提反馈</h3>
      <p>遇到缺陷、想要新功能，或者插件、工坊用得不顺手。</p>
      <p><a href="#提交反馈">怎么提交反馈 →</a></p>
    </td>
    <td width="33%" valign="top">
      <h3>写插件与工坊</h3>
      <p>用公开的 SDK 和命令行做自己的查看器、面板和工作流程，30 秒在本地跑起来。</p>
      <p><a href="https://github.com/kanyun-ai-explore/band-official-plugins">官方插件 →</a><br><a href="https://github.com/kanyun-ai-explore/band-official-workshops">官方工坊 →</a></p>
    </td>
    <td width="33%" valign="top">
      <h3>看设计规范</h3>
      <p>令牌、组件与页面规则，让你的插件看起来、用起来和 Band 本身一样。</p>
      <p><a href="https://kanyun-ai-explore.github.io/band-design/">Band Design →</a></p>
    </td>
  </tr>
</table>

## 开源仓库

| 仓库 | 内容 | 相关的包 |
|---|---|---|
| [Band 官方插件](https://github.com/kanyun-ai-explore/band-official-plugins) | 官方插件源码：查看器、面板、协作组件；写插件时最好的参照 | [![plugin-sdk](https://img.shields.io/npm/v/@kanyun-ai-infra/band-plugin-sdk?label=plugin-sdk)](https://www.npmjs.com/package/@kanyun-ai-infra/band-plugin-sdk) |
| [Band 官方工坊](https://github.com/kanyun-ai-explore/band-official-workshops) | 可直接使用的工坊定义与示例：文档写作、宣传视频、网页、教具等 | [![band-cli](https://img.shields.io/npm/v/@kanyun-ai-infra/band-cli?label=band-cli)](https://www.npmjs.com/package/@kanyun-ai-infra/band-cli) |
| [Band Design](https://github.com/kanyun-ai-explore/band-design) | 设计系统与规范站点：令牌、组件库、基础、60 个组件页、页面与写插件的规则 | [![band-design](https://img.shields.io/npm/v/band-design?label=band-design)](https://www.npmjs.com/package/band-design) |

各仓库都按 [Apache-2.0](LICENSE) 许可。所有 `band-*` 开源仓库目前均暂不接收外部 Pull Request，问题、建议与文档反馈请统一在本仓 [Issues](https://github.com/kanyun-ai-explore/band-community/issues/new/choose) 提交。

## 提交反馈

提交前请先在 Issues 里搜索有没有相同的反馈，然后[选择反馈模板](https://github.com/kanyun-ai-explore/band-community/issues/new/choose)：

| 模板 | 用于 | 需要写清 |
|---|---|---|
| 缺陷报告 | Band 的功能异常或回归 | 版本与环境、复现步骤、预期结果与实际结果 |
| 功能建议 | 新增功能或改进现有体验 | 使用场景、现在怎么做、希望达成的结果 |
| 插件问题 | 官方插件的问题或插件开发体验 | 插件名称、配置、复现步骤 |
| 工坊问题 | 官方工坊的问题或工坊编写体验 | 工坊名称、相关阶段、输入或配置、复现步骤 |

附件只放可以公开的内容：提交前移除凭据、个人信息与内部地址。

## 安全报告

漏洞、越权或可能导致数据泄露的问题，请勿提交到公开 Issue，按[安全策略](SECURITY.md)通过 GitHub [私密漏洞报告](https://github.com/kanyun-ai-explore/band-community/security/advisories/new)提交，注明受影响的组件和版本、复现条件及影响范围。

## 更新记录

面向插件与工坊开发者的变化记在 [CHANGELOG.md](CHANGELOG.md)，例如插件 SDK 新增的类型与接口。

## 许可

[Apache-2.0](LICENSE)
