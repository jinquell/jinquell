<p align="center">
  <img src="assets/banner.ko.svg" width="100%" alt="jedi: AI 에이전트와 함께 일하는 IDE, Pado를 만듭니다">
</p>

<p align="center"><a href="README.md">English</a> &nbsp;|&nbsp; <b>한국어</b></p>

<p align="center">
  <a href="https://kojin0921.tistory.com/"><img src="https://img.shields.io/badge/Blog-kojin0921.tistory.com-0b3b63?style=flat-square" alt="Blog"></a>
  <img src="https://img.shields.io/badge/Based_in-South_Korea-22a5c9?style=flat-square" alt="South Korea">
</p>

취미로 개발을 하고 있습니다. 시간과 토큰을 가장 많이 쏟은 결정체는 처음부터 직접 만들고 있는 **Pado**로, 사람과 AI 에이전트가 나란히 일하는 IDE입니다. 다른 도구들은 제가 불편해서 만들었고, 그대로 공개했습니다.

## 주요 프로젝트

<img src="assets/pado.ko.svg" width="100%" alt="Pado: 에이전트가 병렬로 일하는 동안 코딩을 이어가는 IDE">

<table>
<tr>
<td width="50%" valign="top">

**에이전트 병렬 작업**<br>
Claude Code와 Codex 작업을 나란히 실행하고, 작업마다 Git worktree를 분리합니다.

</td>
<td width="50%" valign="top">

**결정은 한곳에서**<br>
권한 요청과 질문이 한곳에 모입니다. Telegram, Slack, Discord에서도 답할 수 있습니다.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**반영 전에 검토**<br>
에이전트의 변경을 조각(hunk) 단위로 받거나 되돌리고, 검증 보고서를 확인합니다.

</td>
<td width="50%" valign="top">

**한 창에서 전부**<br>
에디터, 디버거, DB Studio, 터미널, 브라우저, MCP와 스킬까지.

</td>
</tr>
</table>

**오케스트레이션 스킬 (공개):** [pado-skills](https://github.com/jinquell/pado-skills)는 Pado에서 도는 에이전트에게 자기 역할(조정자, 계획자, 작업자)과 일을 넘기는 방법을 알려 줍니다.

## 불편해서 만든 것들

<p>
  <a href="https://github.com/jinquell/Starfall"><img src="assets/starfall.ko.svg" width="49%" alt="Starglint: 말이나 글로 Mac 조작"></a>
  <a href="https://github.com/jinquell/pc-remote"><img src="assets/pc-remote.ko.svg" width="49%" alt="pc-remote: 갤럭시용 PC 원격 전원"></a>
</p>

<sub>Starglint(이전 이름: Starfall)는 오픈소스 [Freefall 0.6.0](https://github.com/walidboulanouar/freefall)을 바탕으로 만들었습니다.</sub>

**팀 프로젝트:** [AI_NaviGo](https://github.com/jinquell/AI_NaviGo) (AI 여행 일정 서비스) · [MediFlow](https://github.com/jinquell/MediFlow) (병원 ERP)

## 만드는 원칙

| 쓰던 AI 그대로 | 내 컴퓨터에서 | 결정은 사람이 |
| :---: | :---: | :---: |
| 이미 구독 중인 요금제나 로컬 모델 | 네이티브 앱 우선 | 에이전트는 빠르게 쓰고, 반영은 사람이 확인 |
