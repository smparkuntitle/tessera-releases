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
  최신 버전 <b>0.20.0</b> · 2026-12-24 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.0/Tessera-macOS-0.20.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.0/Tessera-Windows-setup-0.20.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.0/Tessera-Windows-offline-setup-0.20.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.20.0

불필요한 서버 요청을 대폭 줄여 데이터베이스와 인메모리 저장소의 부담을 낮췄어요. 추가 요청 없이 쿼리 조회와 화면 표시에 각각 얼마나 걸렸는지 볼 수 있어요. `EXPLAIN ANALYZE`로 실행 계획을 확인하다가 중지할 수 있고, 앱 전반의 키보드 탐색과 초점 이동, 비밀번호 가림, 확인 창도 다듬었어요.

We’ve cut down on unnecessary server requests to ease the load on databases and in-memory stores. You can see how much time went into querying and how much went into drawing the results, with no extra requests. You can also stop `EXPLAIN ANALYZE` while it runs. We’ve improved keyboard navigation, focus, password masking and confirmation dialogs throughout the app.

**새로 생긴 것**
- SQL 결과 하단에서 [총] 시간과 [조회]·[화면] 시간을 나눠 볼 수 있어요. [총]을 누르면 [첫 행] 또는 [첫 묶음]을 받기까지 걸린 시간과 [수신], [준비 및 전달], [화면] 시간을 자세히 보여 줘요. 시간은 모두 앱에서 측정하므로 서버에 따로 요청하지 않아요.
- The SQL results footer shows [Total], [Query] and [Render] times. Click [Total] to see time to [First row] or [First batch], along with [Fetch], [Setup and handoff] and [Render]. Tessera measures these times locally without another server round trip.
- 인메모리 화면 하단에서도 [총], [엔진 응답], [화면] 시간을 나눠 볼 수 있어요. [엔진 응답]에는 연결과 서버 작업, 네트워크 전송, 응답 해석에 걸린 시간이 포함돼요.
- The in-memory store footer also breaks down [Total], [Engine response] and [Render] times. [Engine response] includes connecting, server work, network transfer and parsing the response.
- 실행 계획을 확인하는 중에 [중지]를 누르면 `EXPLAIN ANALYZE` 같은 작업의 중지를 서버에 요청해요. 계획을 가져오지 못하면 [오류 복사]로 오류 문구를 바로 복사할 수 있어요.
- Click [Stop] to request cancellation of a running operation such as `EXPLAIN ANALYZE`. If Tessera can’t retrieve the plan, use [Copy error] to copy the error message.

**좋아진 것**
- `WHERE` 없는 `DELETE`나 `UPDATE`의 확인 창을 열 때 자동으로 `SELECT COUNT(*)`를 보내지 않아요. 필요할 때 [영향 행 수 세기]를 누르고, 도중에 멈추려면 [세기 그만]을 누르세요.
- Opening the confirmation dialog for a `DELETE` or `UPDATE` without a `WHERE` clause no longer runs `SELECT COUNT(*)` automatically. Click [Count affected rows] when you need a count and [Stop counting] to interrupt it.
- Oracle에서 일반 조회를 보내기 전에 `ROWID`를 쓸 수 있는지 미리 묻지 않아요. 결과를 받은 뒤 편집에 필요할 때 확인하고, 같은 연결과 스키마에서 같은 테이블의 판별 결과를 최대 60초 동안 재사용해요.
- For ordinary Oracle queries, Tessera now checks whether it can use `ROWID` for editing only if needed after the results arrive. It reuses a successful check for the same table on the same connection and schema for up to 60 seconds.
- 창이 비활성화되거나 다른 탭으로 옮기면 인메모리 화면의 실시간 자동 갱신을 끄고, 대화창이 열려 있는 동안에는 잠시 멈춰요.
- In-memory screens turn off live automatic refreshes when the window loses focus or you switch tabs, and pause them while a dialog is open.
- 행 상세 폼, 사이드바, 다른 도구에서 설정을 가져오는 화면, 스키마 비교, 인메모리 화면에서 키보드로 초점을 옮기기 쉽게 하고 좁은 창의 배치를 다듬었어요.
- We improved keyboard focus and narrow-window layouts in the row detail form, sidebar, settings import, schema comparison and in-memory screens.
- 다국어 문구와 테마 색상 조회, 이력의 16진수 변환, 메모리 분석 표의 TSV 복사, 큰 스키마의 자동완성 메뉴 생성에 드는 메모리 할당과 반복 계산을 줄였어요.
- We reduced allocations and repeated work when looking up translations and theme colors, converting history data to hexadecimal (base 16), copying memory analysis tables as TSV and building autocomplete menus for large schemas.

**고친 것** — 연결 실패 알림에서는 안전한 요약과 오류 코드만 먼저 보여 주고, 연결 창에서 원문을 펼쳐 볼 수 있어요. 연결 문자열의 비밀번호 등 자격 증명을 가리고, 토큰이나 비밀번호가 섞여 안전하게 가릴 수 없는 원문은 표시하지 않아요. Connection error banners and dialogs show a safe summary and error code first, and you can expand details in the connection dialog. Tessera masks credentials such as passwords in connection strings and withholds raw messages when it can’t safely hide a token or password. 작성 중인 스니펫을 `Esc`로 닫거나, 결과 편집에서 [전체 취소]를 누르거나, 구조 편집을 초기화할 때 저장하지 않은 변경을 버릴지 먼저 물어봐요. Tessera asks before discarding unsaved changes when you press `Esc` in the snippet editor, click [Discard all] in the results editor or reset structure edits. 메모리 분석의 큰 키 표에서 복사 단추 자리를 고정했어요. 행에 마우스를 올리거나 단추에 키보드 초점을 옮겨도 열 너비가 바뀌지 않아요. The table of large keys in memory analysis reserves space for the copy button. Column widths stay fixed when you hover over a row or move keyboard focus to the button.

**알아 둘 점**
- 커밋하지 않은 변경을 보호하기 위해 수동 커밋 탭이나 트랜잭션이 열린 탭에서는 영향 행 수를 셀 수 없어요. 조회가 표시 행 수 상한에 닿았거나 10초를 넘겼다면 편집을 저장한 뒤 자동으로 다시 조회하지 않아요. 저장한 값을 읽기 전용으로 보여 주고 새로고침을 안내해요. 그 밖에 안전하게 다시 실행할 수 있는 가벼운 조회는 저장 후 자동으로 새로고침해요.
- To protect uncommitted changes, counting is unavailable in manual-commit tabs and tabs with an open transaction. If a query reached the display row limit or took more than 10 seconds, saving edits leaves the saved values read-only and prompts you to refresh. Lighter queries still refresh automatically after saving when it’s safe to run them again.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.20.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.20.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
