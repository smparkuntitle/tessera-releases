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
  최신 버전 <b>0.16.0</b> · 2026-12-18 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.0/Tessera-macOS-0.16.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.0/Tessera-Windows-setup-0.16.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.0/Tessera-Windows-offline-setup-0.16.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.16.0

Redis에서 키를 찾아 JSON 값을 확인하고, SQL 결과의 한 행과 대조해 보세요. 로컬 SQLite 파일을 열거나 두 데이터베이스의 스키마를 비교할 때도 같은 창에서 작업할 수 있어요. Find a Redis key, inspect its JSON value and compare it with a row from your SQL results. You can also open local SQLite files and compare database schemas in the same window.

**새로 생긴 것**
- 인메모리 데이터 탐색에서 편집을 시작하면 원본을 다시 읽어요. Redis와 Valkey는 `WATCH`와 `MULTI`로 충돌을 확인하고, 원본을 모두 확인한 Hash·Set·ZSet은 요소 하나씩 바꿀 수 있어요. 64 KiB를 넘는 값은 동의한 뒤 최대 1 MiB까지 불러와요. 확인창에서 승인한 작업은 한 번만 실행할 수 있어요.
- Starting an edit in the in-memory Data Browser reloads the original value. Redis and Valkey use `WATCH` and `MULTI` to guard against conflicting edits. You can update one Hash, Set or ZSet element at a time when the entire collection can be verified. Loading more than 64 KiB requires your consent, up to 1 MiB. Each confirmation authorizes one write.
- 메모리 분석에서 큰 키와 Memcached 슬랩을 살펴보고, 바이트와 항목 수처럼 단위가 다른 순위는 따로 읽을 수 있어요. 성능에서는 두 시점 사이의 명령 통계 변화와 지연 원인을 살펴보세요. 토폴로지에서는 클러스터 슬롯 16,384개 중 담당 노드가 있는 범위와 Sentinel 상태, 복제 지연을 확인할 수 있어요.
- Memory Analysis shows large keys and Memcached slabs, keeping rankings by bytes and item counts separate. Performance shows changes in command statistics between samples and helps diagnose latency. Topology shows coverage of all 16,384 cluster slots, Sentinel status and replication lag.
- 메시징에서 Pub/Sub 채널을 구독하거나 메시지를 발행하고, Streams 항목을 조회·추가·삭제할 수 있어요.
- In Messaging, subscribe or publish to Pub/Sub channels and browse, add or delete stream entries.
- SQLite 3.49.1이 내장돼 있어 설치 없이 로컬 파일을 열고 트리에서 테이블을 찾을 수 있어요. 프로필 저장과 연결에는 운영체제의 암호 금고를 쓰지 않아요. 새 파일은 확인한 경로가 비어 있을 때만 만들어요. 읽기 전용 연결과 WAL 모드 동시 읽기를 지원해요.
- Built-in SQLite 3.49.1 lets you open local files and browse tables in the tree without installing anything. Saving and opening a connection bypasses the system keychain. Creating a file requires confirmation and fails if the path already exists. You can open files read-only and read concurrently in WAL mode.
- SQL Server 연결에서 다중 데이터베이스 탐색을 켜면 목록에서 데이터베이스를 전환하고 도구막대에서 현재 대상을 확인할 수 있어요. 전환 전에 보낸 요청의 늦은 응답을 무시하고, 다른 데이터베이스의 동명 테이블에 변경이 적용되지 않도록 막아요.
- Enable multi-database browsing for a SQL Server connection to switch databases from a list. The toolbar shows the active database. Tessera discards stale responses after a switch and prevents edits from reaching a table with the same name in another database.
- 스키마 비교(Schema Diff)에서 같은 종류의 연결 두 개를 선택해 카탈로그를 읽기 전용으로 비교하세요. PostgreSQL(16 이상 포함), Oracle(11g와 19c 이상 포함), MySQL/MariaDB, SQL Server, SQLite를 지원해요.
- In Schema Diff, select two connections of the same database type for a read-only catalog comparison. Supported engines include PostgreSQL (including 16 and later), Oracle (including 11g and 19c or later), MySQL/MariaDB, SQL Server and SQLite.
- 기본 내보내기에는 안전하다고 확인된 `CREATE TABLE`과 `NULL`을 허용하는 열의 `ADD`만 담아요. 삭제·변경·축소는 제외하고, 위험한 작업은 따로 확인해야 미리보기가 열려요. 비교 탭에서는 SQL을 실행할 수 없어요.
- The default export contains only verified additions such as `CREATE TABLE` and `ADD` for nullable columns. Drops, changes and narrowing conversions stay out of the export. Risky statements require a separate preview confirmation. The comparison tab cannot execute SQL.
- 앱을 열 때와 사용 중에 주기적으로 새 버전을 확인해요. 기본 사이드바에서 창이 1360×740 이상이면 오른쪽 아래에 작업을 막지 않는 카드가, 더 작으면 위쪽에 36px 띠가 나타나요. 사이드바를 넓히면 카드에 필요한 창 너비도 늘어나요. 오프라인에서는 알림을 띄우지 않아요.
- Tessera checks for updates in the background at startup and periodically while running. With the default sidebar, windows at least 1360×740 show a non-blocking card at the bottom right. Smaller windows use a 36 px strip at the top. A wider sidebar raises the width needed for the card. Offline checks stay silent.
- ‘나중에’를 선택하면 이번 실행 동안만 안내를 닫고, ‘이 버전 건너뛰기’를 선택하면 다음에 앱을 열어도 그 버전을 알리지 않아요. 재시작 직전에 설치 파일의 무결성과 경로를 다시 확인하고, 업그레이드가 끝나면 완료 알림을 한 번 보여 줘요.
- Choose Later to dismiss the offer for this session or Skip This Version to remember your choice across launches. Tessera rechecks the installer’s integrity and path just before restarting and shows a one-time notification after the upgrade.

**좋아진 것**
- 컬렉션 키의 내용을 미리 보고, 지원하는 서버에서는 `SCAN TYPE`으로 자료형을 골라 검색하세요. 접두어별로 키를 접고 펼치거나, 여러 줄로 강조한 JSON에 머리글이 있는 SQL 결과 한 행을 붙여 넣어 필드별로 대조할 수 있어요.
- Preview collection keys and filter by type with `SCAN TYPE` on supported servers. Expand and collapse key prefixes, then paste a SQL result row with headers to compare it field by field with highlighted, multiline JSON.
- 개요의 지표 카드 여섯 개에서 키 수·메모리·적중률 등을 확인하세요. 느린 명령은 인자를 가리고 실제 명령 이름을 보여 줘요. 단축키 표에 인메모리 명령 콘솔을 추가하고 기록 패널에서 같은 내용을 다시 그리는 작업을 줄였어요.
- Six Overview cards show key count, memory use, hit rate and more. Slow Commands shows command names while hiding arguments. The shortcut list now covers the in-memory console, and the history panel skips redundant redraws.

**고친 것** — 쓰기 잠금을 풀면 탭의 자물쇠도 사라져요. 그리드 셀 양끝의 캐리지 리턴(`\r`), 줄 바꿈 없는 공백(NBSP), 전각 공백, 폭 없는 공백은 원본을 바꾸지 않고 화면에서만 구분해요. The tab padlock now disappears when you unlock writes. The grid marks carriage returns (`\r`), non-breaking spaces (NBSP), full-width spaces and zero-width spaces at cell boundaries without changing the stored text.

**알아 둘 점**
- 이 배포판에서는 안전을 위해 Memcached 쓰기(CAS 변경)와 `MONITOR` 실행이 비활성 상태로 잠겨 있어요.
- In this desktop release, Memcached writes (CAS edits) and `MONITOR` remain disabled for safety.
- SQLite는 `WITHOUT ROWID` 테이블도 지원해요. 그리드에서 행과 원본을 확인할 수 있을 때 키가 아닌 셀 하나를 수정하거나 행 하나를 삭제할 수 있어요. 삽입과 일괄 변경은 지원하지 않아요.
- SQLite supports `WITHOUT ROWID` tables. When the grid can identify a row and verify its original values, you can edit one non-key cell or delete one row. Inserts and bulk edits are unavailable.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.16.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.16.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
