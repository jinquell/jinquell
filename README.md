<p align="center">
  <img src="assets/banner.svg" width="100%" alt="jinquell: building Pado, an IDE for working with AI agents">
</p>

<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a></p>

<p align="center">
  <a href="https://kojin0921.tistory.com/"><img src="https://img.shields.io/badge/Blog-kojin0921.tistory.com-0b3b63?style=flat-square" alt="Blog"></a>
  <img src="https://img.shields.io/badge/Based_in-South_Korea-22a5c9?style=flat-square" alt="South Korea">
</p>

I write software as a hobby. **Pado**, an IDE I'm building from scratch where you and your AI agents work side by side, is where most of my time and tokens have gone. My other tools started as things that bugged me, so I built them and made them public.

## Main project

<img src="assets/pado.svg" width="100%" alt="Pado: keep coding while your agents work in parallel">

<table>
<tr>
<td width="50%" valign="top">

**Parallel agents**<br>
Run Claude Code and Codex tasks side by side, each in its own Git worktree.

</td>
<td width="50%" valign="top">

**One decision queue**<br>
Permissions and questions land in one place. Answer from Telegram, Slack or Discord.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Review before merge**<br>
Accept or revert agent changes hunk by hunk, with verification reports.

</td>
<td width="50%" valign="top">

**Everything in one window**<br>
Editor, debugger, DB Studio, terminal, browser, MCP and skills.

</td>
</tr>
</table>

**Orchestration skills (public):** [pado-skills](https://github.com/jinquell/pado-skills) tells an agent its role in Pado (lead, planner or worker) and how to hand work off.

## Built to fix my own annoyances

<p>
  <a href="https://github.com/jinquell/Starfall"><img src="assets/starfall.svg" width="49%" alt="Starglint: operate your Mac by voice or text"></a>
  <a href="https://github.com/jinquell/pc-remote"><img src="assets/pc-remote.svg" width="49%" alt="pc-remote: PC power control from a Galaxy phone"></a>
</p>

<sub>Starglint (formerly Starfall) is built on the open-source [Freefall 0.6.0](https://github.com/walidboulanouar/freefall).</sub>

**Team projects:** [AI_NaviGo](https://github.com/jinquell/AI_NaviGo) (AI travel planner) · [MediFlow](https://github.com/jinquell/MediFlow) (hospital ERP)

## How I build

| Your AI | Your machine | Your call |
| :---: | :---: | :---: |
| Use the plan or local model you already have | Native apps first | Agents write fast, people decide what ships |
