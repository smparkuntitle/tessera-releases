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
  최신 버전 <b>0.17.0</b> · 2026-12-20 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.17.0/Tessera-macOS-0.17.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.17.0/Tessera-Windows-setup-0.17.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.17.0/Tessera-Windows-offline-setup-0.17.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.17.0

이제 ClickHouse에 연결해 데이터를 조회하고 스키마를 비교할 수 있어요. 큰 결과 표를 붙여넣고 복사하는 시간이 줄고, Windows에서 입력을 기다릴 때 CPU를 덜 써요. Connect to ClickHouse to query data and compare schemas. Large pastes and copies are faster, and Tessera uses less CPU while idle on Windows.

**새로 생긴 것**
- 새 연결에서 ClickHouse를 선택하면 HTTPS 포트 `8443`, 데이터베이스 `default`, 인증서와 서버 이름 검증(`verify-full`), 읽기 전용이 기본으로 설정돼요. HTTPS는 SSH 터널로도 연결할 수 있어요. 암호화하지 않은 HTTP는 로컬 루프백에서만 허용해요.
- Choose ClickHouse in New connection to start with HTTPS on port `8443`, database `default`, certificate and hostname verification (`verify-full`) and read-only mode. You can also use HTTPS through an SSH tunnel. Plain HTTP is limited to local loopback connections.
- 객체 탐색기에서 MergeTree 계열 표와 뷰, 사전을 찾아보고 표와 뷰의 데이터를 미리 볼 수 있어요. `EXPLAIN`으로 실행 계획을 확인하고, 스키마 비교로 두 데이터베이스의 차이를 읽기 전용으로 살펴보세요. 사전의 생성문은 연결 정보가 드러나지 않도록 이름만 남기고 정의를 생략해요.
- Browse MergeTree tables, views and dictionaries in the object explorer. Preview tables and views, inspect query plans with `EXPLAIN` and compare schemas in read-only mode. For dictionaries, Tessera shows the object name and omits the definition from the creation statement to protect connection details.
- 조회 결과는 `JSONCompactEachRowWithNamesAndTypes` 형식으로 차례로 받아요. 취소하면 `KILL QUERY`로 현재 사용자의 해당 쿼리만 중단하도록 요청해요. 읽기 전용 연결에서는 실행 전에 SQL을 검사하고 서버에도 `readonly=1`을 요청해요.
- Tessera streams results in `JSONCompactEachRowWithNamesAndTypes` format. Cancel sends a `KILL QUERY` request scoped to your query ID and user. On read-only connections, Tessera checks SQL before execution and sends `readonly=1` to the server.

**좋아진 것**
- Windows에서 화면이 가만히 있으면 화면 갱신 대기(VSync)와 커서 깜빡임을 멈춰요. 화면 스레드에서 2초마다 연결 프로필을 확인하던 작업을 없애고, 저장 등 주기적인 작업은 필요할 때만 깨워요.
- On Windows, Tessera pauses VSync waits and cursor blinking when the window is idle. The UI thread no longer checks connection profiles every two seconds. Periodic tasks such as saving wake only when needed.
- AMD GPU와 1920×1080 60 Hz 화면에서 SQLite에 연결한 뒤 0.16.2와 이번 버전을 장면별로 3쌍씩 번갈아 65초씩 측정했어요. 마지막 입력 후 12초 이상 기다리고 UI 자동화 도구를 연결하지 않은 상태에서 측정했어요. 65초당 프로세스 CPU 사이클은 편집기에 초점이 없을 때 448.2M에서 5.6M으로(약 80배), 편집기에 초점을 둔 화면에서 1,423.3M에서 5.1M으로(약 280배) 줄었어요.
- On a Windows PC with an AMD GPU and a 1920×1080 display at 60 Hz, we alternated three pairs of 65-second idle runs per scene against 0.16.2, with SQLite connected. We waited at least 12 seconds after the last input and left UI Automation detached. Process CPU cycles per 65 seconds fell from 448.2M to 5.6M with the editor unfocused (about 80×) and from 1,423.3M to 5.1M with the editor focused (about 280×).
- 이번 버전은 유휴 시험 6회 모두 0 fps였고, 화면 스레드와 VSync 대기 스레드가 깨어난 횟수도 0회였어요. Windows가 기록한 CPU 시간은 6회 중 5회가 0 ms였어요. 기록 간격은 15.625 ms로, 배율은 정밀 사이클 수로 계산했어요. 전력 소비량은 따로 측정하지 않았어요.
- In all six idle runs, Tessera drew 0 fps and recorded zero wakeups on both the UI and VSync threads. Windows reported 0 ms of CPU time in five runs. It records time in 15.625 ms increments, so the ratios use precise cycle counts. We did not measure power consumption.
- 아래 편집기·결과 표·인메모리·사이드바·ERD·이력 수치는 Apple M4에서 부하가 낮을 때 0.16.2와 이번 버전의 후보 빌드를 한 번에 하나씩 비교한 결과예요. Release 빌드에서 각 작업 구간을 쟀고, 별도 표시가 없으면 중앙값이에요. 배율은 반올림 전 값으로 계산했어요.
- The editor, results, in-memory, sidebar, ERD and history benchmarks below compare 0.16.2 with a preview build of this version. We ran Release builds one at a time under low load on an Apple M4. Times cover the specified operations and are medians unless stated otherwise. Ratios use unrounded values.
- 5.3 MB SQL 문서 끝에서 현재 문장 실행을 요청하는 시간의 95백분위가 5.61 ms에서 0.007 ms로 줄었어요. 색인을 만든 뒤 예열하고 쟀으며, 데이터베이스 실행 시간은 제외했어요. 실행 취소와 다시 실행에 보관하는 문자열의 메모리 예산은 64 MiB예요. 최근 5건은 예산을 넘어도 유지해요.
- At the end of a 5.3 MB SQL document, the 95th percentile for requesting execution of the current statement fell from 5.61 ms to 0.007 ms. We measured after indexing and warm-up, excluding database execution. Undo and redo now share a 64 MiB text budget. The latest five changes are kept even if they exceed it.
- 별도의 짧은 SQL에서 표 5,000개와 열 50,000개를 대상으로 `t.` 뒤에 열 이름을 제안하는 시간의 95백분위가 6.25 ms에서 0.15 ms로 줄었어요. 정렬과 상위 200개 선택을 포함하며, 중앙값 기준으로 약 42배 빨라졌어요.
- In a separate short query with 5,000 tables and 50,000 columns, the 95th percentile for column suggestions after `t.` fell from 6.25 ms to 0.15 ms. This includes sorting and selecting the top 200 matches. Median time improved by about 42×.
- 편집 가능한 표에 탭으로 구분한 5,000행을 붙여넣을 때 9열을 덮어쓰는 시간은 15,936 ms에서 8.2 ms로(약 1,953배), 10열짜리 행을 추가하는 시간은 1,733 ms에서 4.1 ms로(약 420배) 줄었어요.
- Pasting 5,000 tab-separated rows into an editable grid took 8.2 ms instead of 15,936 ms when overwriting nine columns (about 1,953× faster). Appending rows with ten columns took 4.1 ms instead of 1,733 ms (about 420× faster).
- 500 KiB JSON 셀을 스크롤할 때 프레임을 그리는 시간이 436 ms에서 0.29 ms로 줄었어요. 900×700 시험 창에서 각각 20프레임을 쟀고, 픽셀 단위 이동을 가상 목록의 행 단위 이동으로 바꿨어요. GPU 처리와 화면 출력은 제외했어요.
- When scrolling through a 500 KiB JSON cell, draw time per frame fell from 436 ms to 0.29 ms. We measured 20 frames per version in a 900×700 test window. Scrolling changed from pixel offsets to rows in a virtual list. GPU work and display time were excluded.
- 20만 행×10열 결과 문서를 닫을 때 해제 호출이 돌아오는 시간이 12.4 ms에서 0.007 ms로 줄었어요. 메모리 정리는 호출이 돌아온 뒤에도 이어질 수 있어요.
- For a result with 200,000 rows and ten columns, the call to release the document returned in 0.007 ms, down from 12.4 ms. Memory cleanup can continue after the call returns.
- 10만 행×6열 시험에서 복사 요청부터 시험용 클립보드에 기록하기까지의 전체 과정이 약 5.7~11.5배 빨라졌어요. 한 열은 4.61 ms에서 0.81 ms, INSERT 문은 16.15 ms에서 2.44 ms, 전체 표는 22.42 ms에서 1.94 ms로 줄었어요. 세 작업 모두 화면에서 복사 요청이 돌아오는 시간의 95백분위는 1 ms 미만이었어요.
- With 100,000 rows and six columns, total copy time through the test clipboard write improved by about 5.7–11.5×. Times fell from 4.61 ms to 0.81 ms for one column, 16.15 ms to 2.44 ms for INSERT statements and 22.42 ms to 1.94 ms for the entire grid. The 95th percentile for the UI request to return was under 1 ms in all three cases.
- 큰 표를 복사하는 동안 다른 앱이나 입력란에서 새로 복사하거나 잘라낸 내용을 감지하면, 늦게 끝난 복사가 클립보드를 덮어쓰지 않아요. 결과 폼에서 한글 등 입력기 조합을 확정하려고 `Enter`를 눌러도 편집이 닫히지 않아요.
- If Tessera detects a new copy or cut in another app or input field while a large grid copy is running, it discards the late result. In the result form, pressing `Enter` to confirm text with an input method keeps the field open for editing.
- 인메모리 작업대에 키 5,000개를 등록하는 시간이 59.6 ms에서 0.69 ms로 줄었어요(약 86배). Pub/Sub 목록이 1,000줄로 찬 상태에서 한 줄씩 추가하는 배치 처리도 약 12배 빨라졌어요.
- Registering 5,000 keys in the in-memory workbench took 0.69 ms, down from 59.6 ms (about 86× faster). Processing one-message batches in a full 1,000-line Pub/Sub buffer was about 12× faster.
- 지연을 20 ms로 설정한 로컬 TLS 모의 서버에서 500키 `SCAN`을 8번 실행했을 때 형식과 남은 유효 시간 정보가 빠지거나 틀린 행은 0건이었어요. 키 미리보기는 연결 초기화를 제외하고 5왕복에서 2왕복으로 줄었고, 2,000키 메모리 분석은 3.50초에서 0.70초로 약 5배 빨라졌어요.
- On a local mock TLS server with 20 ms of added latency, all eight `SCAN` runs over 500 keys returned complete, correct type and time-to-live data. Key previews took two round trips instead of five, excluding connection setup. Memory analysis of 2,000 keys fell from 3.50 s to 0.70 s (about 5× faster).
- 별도로 LAN의 실제 Redis 서버에서 매번 2,000키를 검사했어요. 메모리 분석과 자주 쓰는 키 분석을 각각 5회씩 실행해 10회 모두 10초 제한 안에 마쳤어요. 메모리 분석 결과는 최대 2,048행까지 표시해요.
- In a separate LAN test against a real Redis server, each run examined 2,000 keys. All ten runs finished within the 10-second limit, five each for memory and hot-key analysis. Memory analysis displays up to 2,048 result rows.
- 사이드바에서 객체 1만 개를 한 글자씩 입력해 필터링하는 시간이 입력당 0.67 ms에서 0.09 ms로 줄었어요(약 7.7배). 표 250개와 관계 1,000개가 있는 ERD는 배치가 약 1.7배, 1200×800 시험 창에서 이동과 확대·축소를 포함한 그리기가 약 2.1배 빨라졌어요.
- Filtering 10,000 sidebar objects as you type took 0.09 ms per keystroke, down from 0.67 ms (about 7.7× faster). With 250 tables and 1,000 relationships, ERD layout was about 1.7× faster. Drawing with pan and zoom in a 1200×800 headless test window was about 2.1× faster.
- 실행 이력 1만 건을 메모리에 불러오는 시간이 65.8 ms에서 1.50 ms로 줄었어요(약 44배). 검색하고 일치한 11건을 정렬하는 작업은 약 9.8배 빨라졌어요. 디스크 읽기, 복호화와 입력 대기 시간은 제외했어요.
- Loading 10,000 history entries into memory fell from 65.8 ms to 1.50 ms (about 44× faster). Searching and sorting the 11 matches was about 9.8× faster. These measurements exclude disk reads, decryption and the delay after typing.
- Oracle 스키마 비교에서 카탈로그 조회를 나눴어요. LAN에서 Oracle 19c에 연결해 표 5개와 4개가 있는 두 스키마를 연속 5회 비교한 결과, 시간 초과 없이 중앙값 0.805초, 첫 회이자 최장 기록은 24.691초였어요. 스냅샷 수집부터 변경 SQL 생성까지 쟀어요. Oracle XE에서도 3회 모두 마쳤어요.
- Tessera now splits catalog queries for Oracle schema comparisons. On a LAN, five consecutive comparisons of two Oracle 19c schemas with five and four tables finished without a timeout. The median was 0.805 s and the first run was the longest at 24.691 s. Timing covered snapshot collection through SQL generation. All three Oracle XE runs also finished.
- 연결 테스트를 바로 취소할 수 있고, 연결 값을 수정하면 이전 테스트 결과가 사라져요. 창의 × 단추로 종료해도 마지막 설정과 세션을 저장해요.
- Cancel a connection test immediately. Changing a connection setting clears the previous result. Closing the window with × saves your latest settings and session.
- 인메모리 작업대에서 키나 검색 조건을 바꿀 때 저장하지 않은 편집 내용을 보호해요. 쓰기 검토 창은 30초 유효 시간 중 남은 시간을 보여 주고, 만료되면 ‘다시 계획’을 선택할 수 있어요.
- The in-memory workbench protects unsaved edits when you switch keys or change the search. The write review shows how much of the 30-second window remains. Once it expires, choose Create new plan.
- Windows 화면 낭독기가 앱을 처음 열 때부터 연결 목록과 SQL 편집기의 초점을 따라갈 수 있도록 UI 자동화(UIA) 정보를 고쳤어요. 복사 알림과 닫기 단추, 연결 계열 선택 단추, 빈 결과 안내에도 읽을 수 있는 이름을 붙였어요.
- Windows screen readers can now follow focus from the connection list to the SQL editor on startup through UI Automation (UIA). The copy notification and its close button, connection family radio buttons and empty results guidance now have accessible names.

**고친 것** — MySQL 8과 5.7, MariaDB에서 `lower_case_table_names=1`일 때 객체 트리와 상세 정보를 불러오다 문자 정렬 규칙이 충돌하던 문제(`ERROR 1271`)를 고쳤어요. Fixed a collation conflict (`ERROR 1271`) when loading the object tree and details on MySQL 8, MySQL 5.7 and MariaDB with `lower_case_table_names=1`. Oracle에서 `CURRENT_SCHEMA`를 바꾼 뒤 세그먼트 정보를 볼 권한이 없는 상태로 표 상세를 반복해서 열 때 발생하던 `ORA-01003`을 고쳤어요. Fixed `ORA-01003` when reopening table details after changing `CURRENT_SCHEMA` in Oracle without permission to read segment information. PostgreSQL 수동 커밋 모드에서 대량 조회 결과를 내보낼 때 불필요한 `BEGIN`을 보내지 않아요. Bulk query exports in PostgreSQL manual commit mode no longer send an unnecessary `BEGIN`.

**알아 둘 점**
- ClickHouse 스키마 비교는 읽기 전용이에요. 데이터 편집, ERD, 트랜잭션과 테이블 가져오기는 아직 지원하지 않아요.
- ClickHouse schema comparisons are read-only. Data editing, ERDs, transactions and table imports are not yet supported.
- Memcached 쓰기(CAS 변경)와 `MONITOR` 실행은 계속 비활성 상태예요.
- Memcached writes (CAS updates) and `MONITOR` remain disabled.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.17.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.17.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
