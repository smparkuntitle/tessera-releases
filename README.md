<!-- 게시할 때 자동으로 만들어지는 파일이에요. 여기서 직접 고치지 마세요. -->
<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Tessera 로고">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>모든 데이터를, 있는 그대로.</b><br>
  Oracle · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite · Redis · Valkey · Memcached를 한 앱에서 다뤄요.
</p>

<p align="center">
  최신 버전 <b>0.16.1</b> · 2026-12-19 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.1/Tessera-macOS-0.16.1.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.1/Tessera-Windows-setup-0.16.1.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.1/Tessera-Windows-offline-setup-0.16.1.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.16.1

고객 정보를 보다가 주문 내역을 확인하고 돌아와도, 열어 둔 쿼리와 결과 표가 제자리에 있어요. Switch from customer records to orders and back. Your query tabs and results stay where you left them.

**새로 생긴 것**
- 이제 연결마다 작업 공간이 따로 있어요. 38px 높이의 제목줄에서 연결 칩을 선택하면 그 데이터베이스의 SQL 탭만 아래에 보여요. 칩에 마우스를 올려 탭 수와 저장하지 않은 변경 사항을 확인하고, 단축키나 명령 팔레트의 ‘연결 작업 공간으로 전환…’으로 다른 연결로 빠르게 이동할 수 있어요.
- Each connection has its own workspace. Select a chip in the 38 px title bar to see just that database’s SQL tabs below it. Hover over a chip to see the tab count and unsaved changes. Use keyboard shortcuts or the workspace switcher in the command palette to change connections.
- 탭을 오가도 결과 문서마다 스크롤 위치와 선택 영역, 열 너비를 기억해요. 앱을 다시 열면 연결별 쿼리 탭을 자동으로 복원하고, 0.16.0에서 저장한 세션도 읽을 수 있어요. 인메모리 작업 공간에서는 중복되는 탭 줄을 숨겨 상단을 두 줄로 정리했어요.
- Each result keeps its scroll position, selection and column widths as you switch tabs. Tessera restores query tabs by connection on startup and can open sessions saved in 0.16.0. In-memory workspaces hide the redundant tab row to keep the header to two rows.

**좋아진 것**
- 앱을 사용하는 동안 새 버전을 확인하는 주기를 6시간에서 4시간으로 줄였어요. 기본 사이드바에서 작업 중인 창이 1100×680 이상이면 오른쪽 아래에 작업을 막지 않는 카드가 떠요. SQL 결과 하단 도구줄이나 인메모리 상태줄 위에 간격을 두고 표시해요. 빈 결과 안내가 보일 때는 기존처럼 1360×740부터 카드를 띄워요.
- While the app is active, Tessera checks for updates every four hours, down from six. With the default sidebar, working windows of 1100×680 or larger show a non-blocking card at the bottom right, clear of the SQL results toolbar or in-memory status bar. The empty results view keeps the 1360×740 threshold.
- 큰 SQL 문서를 편집할 때 입력 지점 뒤의 토큰과 문장 위치를 제자리에서 갱신하고, 텍스트 변경 알림을 탭 변경 알림과 분리했어요. 5만 줄짜리 문서(약 5.3 MB) 앞부분에 한 글자를 입력할 때 가장 큰 단일 메모리 할당이 약 39.6 MB에서 256 B로 줄었어요. 테이블 500개와 열 5,000개로 측정한 자동완성 응답 시간은 절반가량 줄었어요.
- The editor updates token and statement positions in place and sends separate notifications for text and tab changes. The largest single allocation for a keystroke near the start of a 50,000-line SQL document (about 5.3 MB) fell from about 39.6 MB to 256 B. Autocomplete took about half as long with 500 tables and 5,000 columns.
- 큰 결과 표 복사를 백그라운드로 옮겼어요. 10만 행, 10열을 복사할 때 화면 처리에 쓴 시간은 1 ms 미만이었고, CSV와 TSV 변환 시간은 절반가량 줄었어요. 100만 셀에서 한글 검색은 약 19배, 10만 행에서 같은 값의 순서를 유지하는 텍스트 병렬 정렬은 약 4배 빨라졌어요.
- Large copies now run in the background. Copying 100,000 rows across 10 columns took under 1 ms of UI thread time, and CSV and TSV serialization took about half as long. Korean text search across a million cells was about 19 times faster. Stable parallel sorting by text was about four times faster on 100,000 rows.
- Redis와 Valkey는 TLS 설정을 캐시하고 한 요청 안에서 연결을 재사용해요. 키 이름으로 정확히 조회할 때 필요한 연결이 3개에서 1개로 줄었어요. 메모리와 핫키 분석 명령을 묶어 보내 2,000개 키를 분석하는 속도가 약 10~16배 빨라졌어요. 모의 지연 시험과 시간 제한을 늘린 LAN 진단에서 측정한 범위예요. 데이터 탐색 트리의 색인도 개선해 키 추가는 약 13배, 접기와 펼치기는 약 32배 빨라졌어요.
- Redis and Valkey cache TLS settings and reuse connections within each request. An exact key lookup now opens one connection instead of three. Pipelining made memory and hot key analysis about 10 to 16 times faster for 2,000 keys across simulated latency tests and LAN diagnostics with extended timeouts. Tree indexing made appending keys about 13 times faster and collapsing or expanding groups about 32 times faster.
- Oracle Thick 모드에서 한 번에 최대 512행을 받아요. LAN에서 10만 행을 받는 시간이 59.4초에서 17.4초로 줄었고(약 3.4배), 왕복 횟수는 1,002회에서 197회로 줄었어요. 스키마 비교용 카탈로그 조회를 나눠 기존 비교 결과를 유지하면서 Oracle 19c 초기 시험에서 15초 제한에 걸리던 조회를 마칠 수 있었어요. 네트워크와 서버 상황에 따라 여전히 시간 초과가 발생할 수 있어요.
- Oracle Thick mode now fetches up to 512 rows at a time. Fetching 100,000 rows over a LAN took 17.4 seconds, down from 59.4 (about 3.4 times faster), with 197 round trips instead of 1,002. Splitting catalog queries preserved schema comparison results and let queries that hit the 15-second limit in initial Oracle 19c tests finish. Timeouts can still occur depending on network and server conditions.
- 커서를 옮길 때 상태 표시줄 전체를 다시 계산하지 않아요. 객체 검색 결과가 1만 건이어도 화면에 필요한 약 12행만 그려요. 사용하지 않는 동안에는 연결 풀 점검 간격을 자동으로 늘려요. Windows 유휴 시험에서는 0 fps를 유지했어요.
- Moving the cursor skips a full status bar recalculation. Object search renders about 12 rows at a time even with 10,000 matches. Connection pool checks slow down automatically when idle. The Windows idle test held at 0 fps.

**고친 것** — 업데이트 카드가 결과 표 하단 도구줄과 인메모리 상태줄을 가리던 문제를 고쳤어요. 좁은 창에서는 한 줄짜리 안내 띠를 오른쪽 작업 공간 안에만 표시해요. 띠와 카드가 바뀔 때 왼쪽 사이드바가 움직여 연결을 더블클릭하기 어려웠던 문제도 해결했어요. The update card no longer covers the results toolbar or the in-memory status bar. In narrow windows the single-line banner stays inside the workspace on the right. Switching between the banner and card now keeps sidebar connections in place during a double-click. Windows에서 캐시된 화면을 다시 사용할 때도 창 제어 단추가 사라지지 않도록 고쳤어요. Windows now keeps the window controls visible when reusing a cached view.

**알아 둘 점**
- 안전을 위해 이번 버전에서도 Memcached 쓰기(CAS 변경)와 `MONITOR` 실행은 비활성 상태로 유지해요.
- For safety, Memcached writes (CAS updates) and `MONITOR` remain disabled in this release.
- SQLite에서는 기존처럼 한 번에 셀 하나를 수정하거나 행 하나를 삭제할 수 있어요. 스키마 비교의 기본 내보내기에는 안전하다고 확인한 추가 DDL만 담아요.
- SQLite still supports editing one cell or deleting one row at a time. Schema comparison still exports only verified safe, additive DDL by default.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.16.1.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.16.1.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
