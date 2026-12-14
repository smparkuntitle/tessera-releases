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
  최신 버전 <b>0.12.1</b> · 2026-12-14 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.12.1/Tessera-macOS-0.12.1.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.12.1/Tessera-Windows-setup-0.12.1.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.12.1/Tessera-Windows-offline-setup-0.12.1.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.12.1

Windows에서 창의 모든 모서리와 변을 잡고 크기를 조절할 수 있어요. 오래 작업하거나 앱을 잠시 쓰지 않을 때 디스크 쓰기와 불필요한 백그라운드 동작을 줄였어요. On Windows, you can now resize the window from all eight directions. Tessera writes less to disk and wakes up less often during editing and idle time.

**고친 것** — Windows에서 창의 왼쪽 위·왼쪽 아래·오른쪽 아래 모서리나 왼쪽·오른쪽·아래쪽 변을 끌어도 창 크기가 바뀌지 않던 문제를 고쳤어요. 이제 여덟 방향 모두에서 크기를 조절할 수 있어요. 창을 최대화해도 화면 오른쪽 위 끝에서 닫기 단추를 누를 수 있고, 창의 최소 크기는 900×560으로 유지돼요. On Windows, dragging the top-left, bottom-left or bottom-right corner or the left, right or bottom edge now resizes the window. All eight directions work. You can still click the top-right corner of the screen to close a maximized window, and the minimum size remains 900×560.

**좋아진 것**
- 실행 기록이 1,000건 쌓이면 이후에는 200건씩 모아서 정리해요. 쿼리를 실행할 때마다 기록 파일 전체를 다시 쓰던 때보다 전체를 다시 쓰는 횟수가 99.5% 줄었어요. 목록과 검색에는 전과 같이 최신 1,000건만 보여요.
- Once query history reaches 1,000 entries, Tessera rewrites the full file every 200 queries, cutting full rewrites by 99.5%. The list and search still show only the latest 1,000 entries.
- 앱을 쓰지 않을 때는 0.12초마다 업데이트 확인 결과를 살피던 일을 멈추고 결과가 도착할 때까지 기다려요. 다른 창을 쓰는 동안에는 프로필 재확인을 잠시 멈추고, 진단 작업도 덜 자주 실행해요.
- Tessera now waits for update results instead of checking every 120 ms. Profile checks pause until you return to the window, and diagnostics run less often.
- 계속 입력할 때 세션을 자동으로 저장하는 간격을 5초에서 15초로 늘렸어요. 창을 닫아 앱을 종료할 때는 세션을 한 번만 저장해요. 설정이 그대로라면 설정 파일을 다시 쓰지 않아요.
- While you type continuously, Tessera saves your session every 15 seconds instead of every 5. Closing the window to quit saves your session once. Unchanged settings no longer trigger a disk write.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.12.1.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.12.1.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
