<!-- 게시할 때 자동으로 만들어지는 파일이에요. 여기서 직접 고치지 마세요. -->
<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Tessera 로고">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>모든 데이터를, 있는 그대로.</b><br>
  Oracle · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite · ClickHouse · Redis · Valkey · Memcached를 한 앱에서 다뤄요.
</p>

<p align="center">
  최신 버전 <b>0.19.2</b> · 2026-12-24 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.2/Tessera-macOS-0.19.2.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.2/Tessera-Windows-setup-0.19.2.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.2/Tessera-Windows-offline-setup-0.19.2.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.19.2

인메모리 저장소(Redis·Valkey·Memcached) 화면을 처음 쓰는 분도 한눈에 파악하도록 조건 선택과 실행 단추를 분리하고, 키 목록 너비를 끌어서 조절할 수 있게 다듬었어요. 메모리 분석에서 큰 키를 바로 열어 보거나 표를 복사하고, 관리형 서버리스 환경에서도 접두어별 사용량을 볼 수 있어요. 다크·라이트 모드 모두 [삭제] 단추를 또렷한 빨강으로 바꾸고 위험한 동작의 확인 창을 넓혔어요.

The in-memory store screens for Redis, Valkey and Memcached now separate settings from action buttons so you can find your way around on your first visit. Drag the divider to resize the key list. In Memory analysis, you can open large keys, copy tables and see usage by prefix even on managed serverless deployments. In both dark and light modes, [Delete] is now bright red, and confirmation dialogs for risky actions are wider.

**고친 것** — 관리형 서버리스 환경에서 `MEMORY USAGE`를 지원하지 않아도 Redis와 Valkey의 메모리 분석에 접두어별 집계가 나와요. 값 크기(`value_bytes`)와 요소 수(`elements`)는 단위가 달라 따로 합산해요. Memory analysis for Redis and Valkey now shows totals by prefix even when a managed serverless deployment does not support `MEMORY USAGE`. Tessera adds up value sizes (`value_bytes`) and element counts (`elements`) separately.

**새로 생긴 것**
- 데이터 탐색에서 키 목록과 값 미리보기 사이의 경계선을 끌어 너비를 조절하세요. 경계선에 초점을 두고 `←`·`→`를 누르면 조금씩, `Shift+←`·`Shift+→`를 누르면 더 크게 움직여요. `Home`과 `End`로 최소·최대 너비를 선택하고, `Enter`를 누르거나 경계선을 두 번 클릭하면 기본 너비인 320px로 돌아가요. 정한 너비는 다음 실행에도 유지돼요.
- In the Data Browser, drag the divider between the key list and the value preview to resize the list. With the divider focused, use `←` and `→` for small steps or `Shift+←` and `Shift+→` for larger steps. Use `Home` and `End` for the minimum and maximum widths. Press `Enter` or double-click the divider to restore the default width of 320px. Tessera remembers the width the next time you open the app.
- 메모리 분석의 [큰 키 상위 50] 표를 키·노드·크기·동작 네 열로 정리했어요. 노드는 `Primary N1`처럼 역할과 번호로 표시해요. 행이나 [상세 보기]를 누르면 해당 키의 값이 열려요.
- The [Top 50 big keys] table on the Memory screen now shows four columns labeled Key, Node, Usage and Actions. Nodes appear by role and number, such as `Primary N1`. Click a row or [Show details] to open the key’s value.
- [행 복사]로 한 행을, [상위 키 복사]로 해당 단위의 큰 키 표 전체를, [접두어 표 복사]로 접두어별 집계 표를 복사하세요. 탭으로 열을 나눈 TSV 형식이라 스프레드시트에 바로 붙여 넣을 수 있어요.
- Use [Copy row] for one row, [Copy top keys] for the entire table of large keys in the selected unit, or [Copy prefix table] for the totals by prefix. Paste the tab-separated values (TSV) directly into a spreadsheet.

**좋아진 것**
- 인메모리 화면 상단에 한 줄 안내를 더하고 중복된 실행 단추를 정리했어요. 보기, 키 유형, 조회 개수, 표본 키, 제한 시간, 관찰 시간 같은 조건과 [찾기], [정확 조회], [표본 조사], [MONITOR 검토] 같은 실행 단추 사이에 세로 구분선과 여백을 넣었어요.
- A short tip at the top of each in-memory screen explains what you can do there. We removed duplicate buttons and grouped settings such as View, Type, Keys per scan, Sample keys, Time limit and Duration. Vertical dividers and spacing set the action buttons apart, including [Scan], [Exact get], [Sample] and [Review MONITOR].
- 다크·라이트 모드 모두 [삭제]처럼 주의가 필요한 단추는 빨간 바탕에 흰 글자로 대비를 높였어요. 삭제 확인 창은 [취소]에 먼저 초점이 가요.
- In both dark and light modes, buttons for destructive actions such as [Delete] now use white text on a solid red background for better contrast. [Cancel] gets focus first in deletion dialogs.
- 쓰기 잠금을 풀거나 콘솔 기록과 세션 키 목록을 비울 때, 미확정 기록을 정리할 때 확인 창이 열려요. 저장하지 않은 편집을 닫거나 다른 화면으로 이동할 때도 경고를 보여 줘요. 운영 환경에서 표본을 조사하거나 많은 키를 한꺼번에 조사하기 전에는 서버에 미칠 영향을 확인할 수 있어요.
- Tessera asks for confirmation before you unlock writes, clear console history or the session’s key list, or remove an unresolved record. It also warns you before you close an editor or leave a screen with unsaved changes. Before sampling in production or taking a large sample, you can review the potential impact on the server.

**알아 둘 점**
- 운영 환경이거나 환경을 확인할 수 없으면 메모리 분석 화면과 복사한 표에서 키 이름과 접두어를 가려요. 가려진 키는 상세 보기와 개별 행 복사를 사용할 수 없어요. 표를 복사할 때는 수식으로 해석될 수 있는 값 앞에 작은따옴표를 붙여요.
- In production or when the environment is unknown, Tessera masks key names and prefixes in Memory analysis and in copied tables. You can’t open a masked key or copy its row individually. When you copy a table, Tessera adds a leading apostrophe to values that a spreadsheet might interpret as formulas.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.19.2.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.19.2.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
