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
  최신 버전 <b>0.12.0</b> · 2026-12-13 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.12.0/Tessera-macOS-0.12.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.12.0/Tessera-Windows-setup-0.12.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.12.0/Tessera-Windows-offline-setup-0.12.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.12.0

결과 표에서 바뀐 내용을 한눈에 검토하고, macOS와 Windows의 화면 설정에 맞춰 테마를 자동으로 바꿀 수 있어요. Review edits above the grid and let Tessera follow your system theme.

**새로 생긴 것**
- 결과 표에서 값을 고치거나 행을 추가·삭제하면 표 위에 변경 건수가 나타나요. [변경 검토]를 눌러 커밋 전에 원래 값과 새 값을 비교해 보세요. [행 추가]는 편집 중에도 표 오른쪽 아래 같은 자리에 있어요.
- Choose [Review changes] above the grid to compare values before you commit. [Add row] stays in the bottom right as you edit.
- 설정의 [화면]에서 [시스템]을 고르면 macOS나 Windows가 밝은 모드와 어두운 모드 사이를 전환할 때 Tessera도 함께 바뀌어요. 한 가지 테마로 고정하려면 [다크]나 [라이트]를 고르세요.
- Under [Appearance], choose [System] to follow macOS or Windows, or select [Dark] or [Light] to keep one theme.
- 데이터 가져오기 창을 원본 파일, 열 매핑, 적재 방식과 오류 처리의 세 구역으로 나눴어요. [기존 행 모두 삭제 후 적재]는 경고색으로 표시해요. 실행 전에 몇 행을 어떻게 넣을지, 오류가 나면 어떻게 할지, 언제 커밋할지 요약을 확인하세요.
- Import now groups file selection, column mapping and load options into three sections. [Replace all rows] stands out, and a summary shows how rows, errors and commits will be handled.

| 무엇이 | 0.11.0 | 0.12.0 |
|:--|--:|--:|
| macOS 화면 갱신 대기 중 CPU | 0.211716% | **0.000477%** |
| macOS 200KB SQL 편집 시 탭 동기화 시간(36타) | 632.5µs | **54.5µs** |
| Windows VDI(WARP) 200KB SQL 입력 CPU | 23.322% | **19.329%** |

**좋아진 것**
- macOS에서 화면에 변화가 없으면 프레임 요청을 자동으로 멈춰요. 화면 갱신 기능만 따로 30초씩 세 번 측정한 중앙값으로, 유휴 CPU 사용량은 이전의 약 444분의 1이고 디스크 쓰기는 0 B였어요. 긴 SQL은 바뀐 부분만 탭에 반영해요.
- Windows 가상 데스크톱에서 소프트웨어 렌더링(WARP)을 사용하면 200KB SQL을 입력할 때 CPU 사용량이 약 17% 줄었어요. 화면 배율 100%에서 6번 측정한 중앙값이에요.
- On macOS, frame requests stop when the screen is idle. In a 30-second test of the refresh loop, CPU use fell to about 1/444 of its previous level, with 0 B written to disk. Long SQL documents sync only the edits. On Windows with WARP, typing in a 200 KB query used 17% less CPU.
- 메뉴와 목록에서 선택한 항목을 왼쪽 막대 대신 배경색과 테두리로 표시해요. 설정과 연결 등 대화상자 여섯 곳의 왼쪽 기준선을 맞추고, 900×560 창에서 글자를 130%로 키워도 읽기 쉽도록 항목을 줄바꿈해요.
- Spotlight처럼 명령 팔레트에 이름을 입력해 보세요. 지금 쓸 수 있는 명령이 먼저 나오고, 쓸 수 없는 명령에는 이유가 표시돼요.
- Menus and lists highlight the selected row with a background and outline. Six dialogs align labels on the left and wrap controls in narrow windows. The Spotlight-style command palette lists available commands first and explains why others are unavailable.

**고친 것** — 큰 결과 표를 스크롤할 때마다 화면 기록이 메모리에 쌓이던 문제를 없앴어요. 20만 행을 오가며 10만 프레임 넘게 확인했을 때 이 기록이 차지한 메모리는 0 B였어요. 숫자 열은 제목과 값을 오른쪽에 맞춰요. 정수 기본 키(PK)와 주문 번호 같은 ID에는 천 단위 쉼표를 붙이지 않아요. SQL 편집기에서는 `>=` 같은 연산자를 입력한 두 글자 그대로 보여 줘요. Scrolling large results no longer accumulates frame records in memory. Numeric headers line up with their values, integer keys appear without thousands separators, and SQL operators such as `>=` stay as typed.

**알아 둘 점**
- 다시 연결했을 때 미커밋 변경이 사라졌다면 첫 줄에 사라진 SQL 문장 수가 표시돼요. 커밋 결과를 알 수 없다는 안내가 나오면 다시 실행하기 전에 실제 데이터를 조회해 주세요.
- Windows의 같은 WARP 시험에서 편집기를 마우스 휠로 스크롤할 때는 CPU 사용량이 52.338%에서 58.739%로 늘었어요.
- After reconnecting, the first line reports how many uncommitted statements were lost. If the commit outcome is unknown, check the data before you retry. In the same Windows WARP test, scrolling the editor with the mouse wheel used about 12% more CPU.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.12.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.12.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
