<!-- 게시할 때 자동으로 만들어지는 파일이에요. 여기서 직접 고치지 마세요. -->
<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Tessera 로고">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>모든 데이터를, 있는 그대로.</b><br>
  Oracle · PostgreSQL · MySQL/MariaDB · SQL Server를 한 앱에서 다뤄요.
</p>

<p align="center">
  최신 버전 <b>0.15.1</b> · 2026-12-18 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.15.1/Tessera-macOS-0.15.1.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.15.1/Tessera-Windows-setup-0.15.1.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.15.1/Tessera-Windows-offline-setup-0.15.1.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/preview-dark.webp">
    <img src="assets/preview-light.webp" width="880" alt="Tessera 메인 화면 — 연결 목록, SQL 편집기, 결과 표(예시 자료)">
  </picture><br>
  <sub>운영 연결은 빨간 표시로 구분하고, 바꾸는 문장은 한 번 더 확인한 뒤 실행해요.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/preview-edit-dark.webp">
    <img src="assets/preview-edit-light.webp" width="880" alt="결과 표 편집 화면 — 바뀐 셀과 지울 행 표시, 변경 검토 단추(예시 자료)">
  </picture><br>
  <sub>결과 표에서 바로 고치고, 바뀐 셀과 지울 행을 검토한 뒤 커밋해요.</sub>
</p>

## 이번 버전 0.15.1

선택한 메뉴와 결과 탭을 코발트 블루로 표시해요. 인메모리 모니터링에서는 적중률이 떨어지거나 지연이 길어진 구간을 다섯 가지 색으로 구분할 수 있어요. Cobalt blue highlights the selected menu item and results tab. Five colors help you spot dips in cache hit rate and spikes in latency.

**좋아진 것**
- 다크·라이트 테마의 옥색 강조색을 차분한 코발트 블루(Cobalt Blue)로 바꿨어요. 글자와 버튼은 배경과 충분한 대비를 유지하면서, 오래 작업할 때 눈이 덜 피로하도록 주변의 색 강조를 줄였어요.
- Both themes now use cobalt blue in place of teal. Text and controls retain their contrast against the background, with fewer competing highlights to ease eye strain during long sessions.
- 넓은 창에서는 Redis와 Valkey의 개요, 데이터 탐색, 명령 콘솔, 모니터링, 클라이언트, 느린 명령을 상단 탭으로 바로 열 수 있어요. 창이 좁아지면 같은 메뉴를 드롭다운에서 선택해요. Memcached에는 느린 명령 탭이 없어요.
- In a wide window, use the tabs at the top to switch between Overview, Data Browser, Command Console, Monitoring, Clients and Slow Commands for Redis and Valkey. The tabs collapse into a dropdown in narrower windows. Memcached omits Slow Commands.
- 적중률·처리량·네트워크 전송량은 값이 클수록 `빨강 → 주황 → 노랑 → 녹색 → 파랑`으로 표시해요. CPU 사용률·지연 시간·메모리 사용량은 값이 클수록 부담이 커져서 `파랑 → 녹색 → 노랑 → 주황 → 빨강` 순으로 바뀌어요.
- As hit rate, throughput or network traffic rises, the bars change from red to orange, yellow, green and blue. Higher CPU usage, latency and memory use indicate more load, so those bars run from blue through green, yellow and orange to red.
- 차트마다 가로 안내선 세 개를 넣고 막대 사이를 띄운 뒤 윗부분을 강조했어요. 현재 값과 최소·평균·최대 값을 MiB, KiB/s, k ops/s, ms, % 같은 단위로 읽고, 범례에서 다섯 색의 순서를 확인하세요.
- Three horizontal guides, gaps between bars and highlighted tops make heights easier to compare. Each chart shows the current value, minimum, average and maximum in units such as MiB, KiB/s, k ops/s, ms and %. A five-color legend shows which way the scale runs.
- 느린 명령에서는 서버 실행 시간을 1ms, 10ms, 100ms 기준으로 나눠 네 가지 색의 카드에 명령 수를 보여 줘요. 개요, 데이터 탐색, 명령 콘솔, 클라이언트와 상태줄도 여백과 경계를 다듬었어요. 쓰기 확인창에서는 화면 읽기 프로그램이 대상과 작업 요약, 경고, 확인 문구를 각각 읽어 줘요.
- Slow Commands groups server execution times into four color-coded cards with cutoffs at 1, 10 and 100 ms. We refined spacing and borders in Overview, Data Browser, Command Console, Clients and the status bar. Screen readers can now identify the target, action summary, warning and confirmation phrase separately before a write.

**고친 것** — 팝업·드롭다운·자동완성 메뉴, 결과·실행 계획·메시지 탭과 행 편집 폼의 수정한 칸에서 한쪽만 굵은 테두리가 둥근 모서리를 따라 휘어 보이던 문제를 고쳤어요. 선택한 항목과 수정한 칸은 네 면의 두께를 1px로 맞추고 배경색으로 구분해요. Fixed curved edges caused by a thicker border on one side of popup, dropdown and autocomplete items, the Results, Execution Plan and Messages tabs, and edited fields in the row form. Selected items and edited fields now use an even 1 px border and a tinted background.

**알아 둘 점**
- 메모리 사용량, 처리량, 네트워크 전송량의 색은 최근 관측한 최댓값을 기준으로 정해요. 메모리 막대가 빨간색이어도 서버 메모리가 가득 찼다는 뜻은 아니에요.
- Memory, throughput and network traffic are colored relative to their highest recent reading. A red memory bar alone does not mean the server is out of memory.
- 가상 데스크톱(VDI)에서도 차트는 다중 샘플링(MSAA) 없이 그려요. 모니터링을 멈추거나 다른 탭으로 옮기면 유휴 차트는 다시 그리지 않아요(0fps).
- Charts render without multisample anti-aliasing (MSAA), including on virtual desktops (VDI). When you pause monitoring or switch tabs, idle charts stop redrawing (0 fps).

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.15.1.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.15.1.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
