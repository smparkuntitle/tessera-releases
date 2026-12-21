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
  최신 버전 <b>0.18.0</b> · 2026-12-22 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.18.0/Tessera-macOS-0.18.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.18.0/Tessera-Windows-setup-0.18.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.18.0/Tessera-Windows-offline-setup-0.18.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.18.0

세션 모니터에서 쿼리가 어떤 세션을 기다리는지 확인하세요. 같은 탭에서 두 결과 표의 셀을 비교하고, SQL을 고친 뒤 실행 계획이 어떻게 달라졌는지도 볼 수 있어요. See which session is holding up a query in Session Monitor. Compare two result sets cell by cell and see how the execution plan changes after you edit your SQL.

**새로 생긴 것**
- PostgreSQL, MySQL, MariaDB, Oracle(11g XE·19c), SQL Server, ClickHouse에 연결한 뒤 `Ctrl+Shift+M`(macOS `⌘⇧M`)으로 세션 모니터를 열어 보세요. 쿼리 메뉴와 명령 팔레트에서도 열 수 있어요.
- Open Session Monitor with `Ctrl+Shift+M` (`⌘⇧M` on macOS), from the Query menu or from the command palette. It supports PostgreSQL, MySQL, MariaDB, Oracle (11g XE and 19c), SQL Server and ClickHouse.
- 별도의 읽기 전용 연결로 세션을 조회해요. 작업 중인 트랜잭션은 그대로 유지되고, PostgreSQL에서 이미 실패한 트랜잭션(`25P02`)도 자동으로 롤백하지 않아요. ClickHouse를 제외한 다섯 데이터베이스에서는 권한이 허용하는 범위에서 어떤 세션이 다른 세션을 막고 있는지 차단 관계를 볼 수 있어요.
- A separate read-only connection collects session data. It leaves your transaction intact, even if it has already failed in PostgreSQL (`25P02`). On all five databases other than ClickHouse, the blocking tree shows which sessions hold up others, subject to your permissions.
- 직접 새로 고치거나 자동 새로 고침 간격을 선택하세요. 다른 탭으로 옮기거나 모니터 탭을 닫으면 주기적인 조회가 멈춰요. 앱을 종료할 때 모니터 탭은 복원 목록에 저장하지 않아요.
- Refresh manually or choose an automatic refresh interval. Polling stops when you switch away from the monitor tab or close it. Tessera leaves monitor tabs out of the saved session when you quit.
- 한 탭에 결과가 두 개 이상 있으면 [비교]를 눌러 두 표를 셀 단위로 비교하세요. 결과 비교 탭에서 같음·변경·추가·삭제 건수와 바뀐 셀의 이전 값과 새 값을 볼 수 있어요. 한쪽 결과가 잘렸거나 일부만 로드됐다면 요약에 비교 범위가 표시돼요.
- With at least two results in one tab, choose Compare to see unchanged, changed, added and deleted row counts and the old and new values in each changed cell. The summary flags a limited comparison if either result was truncated or only partially loaded.
- 행은 행 번호나 키 열로, 열은 이름이나 위치로 맞출 수 있어요. 앞뒤 공백과 대소문자를 무시하거나 차이만 볼 수 있어요. A와 B를 바꾸고 다시 비교하거나 차이를 복사하거나 파일로 저장할 수 있어요.
- Match rows by position or key columns and columns by name or position. Ignore leading and trailing spaces or letter case, or show only differences. You can swap A and B, rerun the comparison, copy the differences or save them to a file.
- 저부하 Apple M4에서 이번 버전의 Release 후보 빌드로 양쪽에 각각 10만 행×10열을 놓고 비교 계산을 5회씩 측정했어요. 입력 생성 시간을 뺀 중앙값은 행 번호 기준 5.29 ms, 정수 키 한 열 기준 44.44 ms, 앞뒤 공백과 대소문자를 무시한 문자 키 두 열 기준 106.25 ms였어요.
- On an Apple M4 under low load, we timed five comparisons per mode in a Release build of the candidate, with 100,000 rows and 10 columns on each side. Excluding input generation, median computation times were 5.29 ms by row position, 44.44 ms with one integer key and 106.25 ms with two text keys ignoring surrounding whitespace and case.
- 같은 탭에서 실행 계획을 두 번 이상 조회한 뒤 ‘직전 계획과 비교’를 켜면 직전 계획(A)과 현재 계획(B)의 비용, 시간, 예상 행 수, 전체 읽기와 주의 항목을 대조할 수 있어요. 노드마다 변경·추가·삭제를 표시해요. 단위나 실측 여부가 달라 직접 비교할 수 없는 지표는 이유를 알려 줘요.
- After requesting two plans in the same tab, choose Compare with previous plan to compare cost, time, estimated rows, full scans and warnings between the previous plan (A) and the current one (B). Markers identify changed, added and removed nodes. If units or measurement types differ, Tessera explains why a metric cannot be compared.
- ClickHouse 24.8에서 `EXPLAIN PLAN indexes = 1` 결과를 트리와 그래프로 볼 수 있어요. `ReadFromMergeTree` 노드에서 `PrimaryKey`의 키, 파트와 그래뉼 정보를 확인하세요. `EXPLAIN PIPELINE`은 원문 그대로 보여 줘요.
- View ClickHouse 24.8 `EXPLAIN PLAN indexes = 1` output as a tree or graph. The `ReadFromMergeTree` node shows `PrimaryKey` details including keys, parts and granules. Tessera preserves the original `EXPLAIN PIPELINE` text.
- 스키마 비교에서 일반 비고유 인덱스 생성(`CREATE INDEX`)과 데이터 손실 없이 `NULL`을 허용하거나 열 너비를 늘릴 수 있는 변경도 기본 내보내기에 포함해요. 새 표를 만드는 `CREATE TABLE`은 열 변경과 인덱스 생성보다 먼저 나와요.
- Schema comparison now includes ordinary non-unique indexes (`CREATE INDEX`) and safe column changes, such as allowing `NULL` or increasing column width, in the default export. `CREATE TABLE` statements come before column changes and index creation.
- 고유 인덱스, 표현식 인덱스, 부분 인덱스와 기본값이 아닌 정렬 규칙을 잃을 수 있는 열 변경은 기본 내보내기에서 제외해요. 이런 항목과 MySQL의 `VARCHAR` 너비 확대는 직접 검토해 주세요.
- The default export excludes unique, expression and partial indexes and column changes that could lose a non-default collation. Review these changes and MySQL `VARCHAR` widening manually.

**좋아진 것**
- Oracle에서 `CURRENT_SCHEMA`로 다른 소유자의 표 상세를 열 때 제약 조건의 기본 정보와 열 정보를 각각 하나의 뷰에서 읽어요. 외래 키가 있을 때만 참조 키를 조회해요.
- When you use `CURRENT_SCHEMA` to inspect another owner’s table in Oracle, Tessera reads constraint definitions and columns from separate views. It looks up referenced keys only when the table has foreign keys.
- LAN의 Oracle 19c에서 목록을 포함한 첫 전체 상세 조회는 0.17.0의 69.77초에서 이번 후보의 18.91초로 약 72.9% 짧아졌어요. 서로 다른 시점에 한 번씩 관측한 결과로, 서버 캐시나 부하의 영향은 분리하지 않았어요.
- On Oracle 19c over a LAN, the first full table detail request including the listing took 69.77 s in 0.17.0 and 18.91 s in this candidate, about 72.9% less time. We measured each version once at different times and did not isolate server cache or load effects.
- 같은 표에서 목록 조회를 뺀 후속 상세 조회 5회 중 4회는 155.9~263.7 ms, 나머지 1회는 4,669.7 ms였어요. 세그먼트 조회 권한이 없으면 크기를 `NoPrivilege`로 처리했고, 상세·세그먼트 조회 기록에 `ORA-01003`은 없었어요.
- Excluding the listing, four of five subsequent detail requests for the same table took 155.9–263.7 ms. The other took 4,669.7 ms. Missing segment privileges produced `NoPrivilege` for the size. The detail and segment logs contained no `ORA-01003` errors.
- 긴 SQL 문서를 편집할 때 문장 경계를 바뀐 부분부터 갱신해요. 저부하 Apple M4에서 0.17.0과 이번 후보의 Release 빌드를 번갈아 장면별로 각 25개 표본을 측정했어요. 5.3 MB 문서의 앞·중간·끝에서 시험한 9개 장면에서 타건 배치의 중앙값이 9.7~37.7% 줄고, 키 한 번을 누를 때 가장 큰 단일 메모리 할당이 192 B에서 128 B로 줄었어요.
- When you edit long SQL documents, Tessera updates statement boundaries incrementally. We alternated Release builds of 0.17.0 and this candidate on an Apple M4 under low load, collecting 25 samples per version per scenario. Across nine typing scenarios at the start, middle and end of a 5.3 MB document, median batch times fell by 9.7–37.7%. The largest single allocation per keystroke fell from 192 B to 128 B.
- 같은 교차 측정에서 SQL 5만 줄 전체를 문장으로 나누는 시간의 중앙값은 16.96 ms에서 13.80 ms로 18.7% 줄었어요.
- In the same alternating runs, the median time to split 50,000 lines of SQL into statements fell by 18.7%, from 16.96 ms to 13.80 ms.
- AMD GPU와 1920×1080 60 Hz 화면을 갖춘 Windows PC에서 SQLite에 연결하고 0.17.0과 이번 후보를 번갈아 측정했어요. 마지막 입력 후 최소 12초를 기다린 뒤 65초씩 측정한 이번 후보의 유휴 시험 6회 모두 화면 갱신 대기(VSync) 스레드와 UI 스레드가 깨어난 횟수는 각각 0회였고, 화면도 다시 그리지 않았어요(0 fps).
- On a Windows PC with an AMD GPU and a 1920×1080 display at 60 Hz, we connected to SQLite and alternated 0.17.0 with this candidate. We waited at least 12 seconds after the last input before each 65-second idle run. In all six candidate runs, the VSync and UI threads recorded zero wakeups and Tessera drew no frames (0 fps).
- 공개 README의 지원 데이터베이스 목록에 ClickHouse를 추가했어요.
- The public README now lists ClickHouse among the supported databases.

**고친 것** — 세션 복원 기록을 스레드별로 분리해 병렬 시험에서 다른 복원 결과를 덮어쓰던 문제를 고쳤어요. Each thread now keeps its own session restore report, so parallel tests no longer overwrite each other’s results. PostgreSQL 로컬 터널에서 `localhost`의 IPv6 연결이 거절되면 세션 모니터의 보조 연결도 IPv4로 다시 시도해요. If a local PostgreSQL tunnel refuses the IPv6 connection to `localhost`, the monitor’s secondary connection retries over IPv4. Oracle 11g XE가 지원하지 않는 `FETCH FIRST`와 `CON_ID` 때문에 세션 모니터 조회가 실패하던 문제를 고쳤어요. 이 버전에서는 `ROWNUM`으로 행 수를 제한해요. Session Monitor now uses `ROWNUM` on Oracle 11g XE and avoids unsupported `FETCH FIRST` and `CON_ID` references that caused sampling to fail. ClickHouse 읽기 전용 검사기가 `EXPLAIN PLAN indexes = 1`을 잘못 차단하던 문제를 고쳤어요. The ClickHouse read-only check now accepts `EXPLAIN PLAN indexes = 1`.

**알아 둘 점**
- 안전을 위해 세션 모니터에서 다른 세션의 쿼리를 취소하거나 세션을 강제로 종료하는 기능은 이번 버전에서 꺼져 있어요. 직접 실행한 쿼리는 계속 취소할 수 있어요.
- For safety, Session Monitor cannot cancel another session’s query or terminate that session in this release. You can still cancel your own running query.
- ClickHouse에서는 현재 노드에서 해당 계정으로 볼 수 있는 실행 중 쿼리(`system.processes`)만 표시하고 락 차단 관계는 표시하지 않아요. SQLite와 인메모리 연결에서는 세션 모니터를 지원하지 않아요.
- For ClickHouse, the monitor shows only running queries visible to your account on the current node through `system.processes`. It does not show lock blockers. Session Monitor is unavailable for SQLite and in-memory connections.
- ClickHouse 스키마 비교는 계속 읽기 전용이에요. Memcached 쓰기(CAS 변경)와 `MONITOR` 실행도 계속 비활성 상태예요.
- ClickHouse schema comparison remains read-only. Memcached writes (CAS updates) and `MONITOR` execution remain disabled.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.18.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.18.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
