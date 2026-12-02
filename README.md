<!-- 近期合并记录由 scripts/update_profile.py 自动更新。 -->
<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./banner/profile-cover-still.png">
    <img src="./banner/contribution-flow.svg" alt="Duo 的开源贡献手记：SQL 对齐、水文曲线和文件路径" width="100%">
  </picture>
</p>

我是 Duo。我喜欢追查那些结果看起来合理、仔细一看却有问题的程序。下面是我参与并已合并的三个改动。

- 在 SQLFluff，我发现格式化宽表查询时，程序会反复遍历同一段语法树。改成一次查找对齐位置后，在我的 Windows 测试里，一条 200 列查询的对齐检查从 33.6 秒降到了 1.37 秒。[SQLFluff #8869](https://github.com/sqlfluff/sqlfluff/pull/8869)
- 在 AquaScope，我给新西兰河段做了 GEOGLOWS 和 SWORD 的对照表。构建程序筛过 15,691 条河段，给其中 1,078 条分配了候选编号，14 条有歧义的河段留空，供以后复核。[AquaScope #850](https://github.com/Rekin226/aquascope/pull/850)
- 在 fd，我修过一个 Windows 上容易误判的问题：共享目录里明明有文件，搜索却没有输出。原因是处理扩展路径时丢了绝对路径前缀。我保留了对应的回归测试。[fd #2208](https://github.com/sharkdp/fd/pull/2208)

这些开源贡献使用了 AI 辅助。最近合并的其他改动可以在 [我的 GitHub PR 记录](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3ADuo-ee) 中找到。

### 近期合并的贡献

<details>
<summary>展开最近更新的八条合并记录</summary>

<!-- MERGED:START -->
| 仓库 | PR | 改动 |
|:--|:--|:--|
| [Rekin226/aquascope](https://github.com/Rekin226/aquascope) | [#846](https://github.com/Rekin226/aquascope/pull/846) | Resample ungrouped tables to daily means |
| [Rekin226/aquascope](https://github.com/Rekin226/aquascope) | [#850](https://github.com/Rekin226/aquascope/pull/850) | Build the NZ GEOGLOWS-to-SWORD Archive crosswalk |
| [Rekin226/aquascope](https://github.com/Rekin226/aquascope) | [#843](https://github.com/Rekin226/aquascope/pull/843) | Preserve numeric observations when filling missing values |
| [Rekin226/aquascope](https://github.com/Rekin226/aquascope) | [#842](https://github.com/Rekin226/aquascope/pull/842) | Preserve normal observations when outlier indexes repeat |
| [Rekin226/aquascope](https://github.com/Rekin226/aquascope) | [#841](https://github.com/Rekin226/aquascope/pull/841) | Report day-long outages in subdaily quality records |
| [Rekin226/aquascope](https://github.com/Rekin226/aquascope) | [#780](https://github.com/Rekin226/aquascope/pull/780) | feat: look up names for snapped river reaches |
| [Rekin226/aquascope](https://github.com/Rekin226/aquascope) | [#834](https://github.com/Rekin226/aquascope/pull/834) | Record the fingerprint of the result Studio actually saves |
| [Pr0xS/PixelDeck](https://github.com/Pr0xS/PixelDeck) | [#105](https://github.com/Pr0xS/PixelDeck/pull/105) | fix: explain when groups export at Base size |
<!-- MERGED:END -->

</details>

### 我平时关注什么

解析器怎样兼顾灵活性与准确性，开发工具还能怎样提速，以及手里的数据究竟能支持哪些判断。我也喜欢追问：一个测试通过了，它真的覆盖了用户遇到的问题吗？

<sub>Duo-ee 的意思是「对！」。</sub>
