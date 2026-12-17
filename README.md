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
  최신 버전 <b>0.15.0</b> · 2026-12-18 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.15.0/Tessera-macOS-0.15.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.15.0/Tessera-Windows-setup-0.15.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.15.0/Tessera-Windows-offline-setup-0.15.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.15.0

Redis, Valkey, Memcached 연결을 SQL 연결 옆에서 열 수 있어요. 키가 언제 만료되는지 확인하고, 캐시 적중률이 떨어진 구간과 느린 명령을 살펴보세요. Open Redis, Valkey and Memcached alongside your SQL connections. Check when a key expires, spot dips in cache hit rate and investigate slow commands.

**새로 생긴 것**
- 사이드바에서 인메모리 연결을 열면 전용 작업 탭이 생겨요. 개요에서 서버 상태와 이상 징후를 확인한 뒤 데이터 탐색, 명령 콘솔, 모니터링, 클라이언트, 느린 명령으로 이동할 수 있어요. 열어 둔 SQL 탭과 트랜잭션은 그대로 유지돼요.
- Open an in-memory connection in the sidebar to get a dedicated workspace. Start in Overview to check server health and warnings, then switch to the data browser, command console, monitoring, clients or slow commands. Your SQL tabs and transactions stay in place.
- Redis와 Valkey에서는 SCAN으로 키를 조금씩 불러와요. 구분자로 묶인 키를 따라가거나 HSCAN, SSCAN, ZSCAN으로 해시, 집합, 정렬 집합 안을 검색하세요. Memcached는 정확한 키를 입력해 Meta 명령 mg로 조회해요.
- Redis and Valkey load keys in batches with SCAN. Browse keys by separator or search inside hashes, sets and sorted sets with HSCAN, SSCAN and ZSCAN. For Memcached, enter the exact key to look it up with the Meta command mg.
- 키를 선택하면 남은 시간(TTL)과 값을 확인할 수 있어요. 문자열 미리보기는 최대 64 KiB로 제한해요. JSON과 Gzip을 읽고 바이너리는 16진수(Hex)로 볼 수 있어요. 큰 값이 중간에 잘리면 JSON은 자동 판독으로, Gzip은 Hex로 전환해요.
- Select a key to check its time to live (TTL) and value. String previews are limited to 64 KiB. Inspect JSON and Gzip data or view binary values in hex. For truncated previews, JSON switches to automatic detection and Gzip switches to hex.
- 명령 콘솔은 읽기 전용으로 시작해요. 쓰기가 허용된 대상에서 잠금을 풀고 실행 계획을 확인해야 만료 시간이 있는 새 키 한 개를 만들 수 있어요. Redis와 Valkey는 SET NX PX로 기존 값을 보호해요. Memcached의 add는 TLS와 별도 쓰기 승인이 필요하며 기본 연결에서는 차단돼요.
- The command console starts in read-only mode. On a target that allows writes, unlock it and confirm the plan to create one new key with an expiry. Redis and Valkey use SET with NX and PX to prevent overwrites. Memcached add requires TLS and separate write approval, so it is blocked on default connections.
- KEYS *, FLUSHALL, EVAL 같은 고위험 명령은 실행 전에 차단해요. 민감한 명령 인자와 클라이언트 정보는 가리고, 콘솔 이력은 현재 세션에 최대 100건만 남겨요.
- Tessera blocks high-risk commands such as KEYS *, FLUSHALL and EVAL before execution. It masks sensitive command arguments and client details and keeps up to 100 console entries in the current session.
- 모니터링에서는 최근 구간과 누적 적중률을 따로 보여 줘요. Redis와 Valkey의 Primary 합계에서 복제본은 제외해요. 느린 명령에서는 Redis의 SLOWLOG와 Valkey 8.1 이상의 COMMANDLOG 기록을 마이크로초(µs) 단위로 확인하고, 서버에 다시 요청하지 않고도 패턴별로 묶어 볼 수 있어요.
- Monitoring separates the latest interval’s hit rate from the cumulative rate. Primary totals for Redis and Valkey exclude replicas. The slow commands view preserves microsecond (µs) timings from Redis SLOWLOG and Valkey 8.1+ COMMANDLOG. Group the loaded records by pattern without querying the server again.
- 인메모리 연결 설정은 SQL 프로필과 분리해 kv-profiles.json에 저장해요. 암호화 금고에서 데이터 서버, Sentinel, SSH 로그인, SSH 키, TLS 키의 비밀번호 다섯 항목을 새 세대로 함께 교체해요.
- In-memory connection settings live in kv-profiles.json, separate from SQL profiles. The encrypted vault rotates five secret slots together for the data server, Sentinel, SSH login, SSH key and TLS key.
- SSH 점프 서버를 통해 여러 노드에 연결할 때 허용된 주소와 TLS 서버 이름(SNI)을 확인해요. 상호 TLS 인증(mTLS)을 지원하고, 클러스터에서는 MOVED와 ASK 응답을 따라가며 복제본을 구분해요. Sentinel 장애 전환을 감지하면 쓰기를 다시 잠그고 이전 실행 계획을 무효화해요.
- When connecting to multiple nodes through an SSH jump host, Tessera checks allowed addresses and TLS server names (SNI). It supports mutual TLS (mTLS), follows MOVED and ASK redirects in clusters and distinguishes replicas. A detected Sentinel failover locks writes again and invalidates the previous plan.

**좋아진 것**
- MariaDB에서 시퀀스(SEQUENCE)를 목록과 검색으로 찾고, 다음 번호를 쓰지 않고 SHOW CREATE SEQUENCE로 정의를 확인하세요. 이력을 관리하는 SYSTEM VERSIONED 테이블에는 표식을 붙이고 결과 표에서 편집을 막아요.
- Browse and search MariaDB sequences. SHOW CREATE SEQUENCE displays the definition without consuming the next number. Tessera marks SYSTEM VERSIONED tables and blocks edits in the results grid.
- Oracle에서는 시스템 스키마를 숨겨도 현재 스키마(CURRENT_SCHEMA)가 보여요. 패키지 명세(PACKAGE_SPEC)와 본문(PACKAGE_BODY)을 따로 탐색하고 각각의 DDL을 열 수 있어요.
- In Oracle, CURRENT_SCHEMA stays visible even when system schemas are hidden. Browse package specifications (PACKAGE_SPEC) and bodies (PACKAGE_BODY) separately and open the DDL for each.
- 결과 표는 한 화면을 그리는 동안 보이는 행의 정보를 재사용해요. 모니터링의 계단형 차트는 사각형으로 그려 다중 샘플링(MSAA)이 필요 없어요. 모니터링을 멈추거나 탭이 비활성 상태가 되면 유휴 상태에서 차트를 다시 그리지 않아요.
- The results grid reuses visible row information within each frame. Monitoring draws stepped charts with rectangles, avoiding multisample anti-aliasing (MSAA). Idle charts stop redrawing when you pause monitoring or switch away from the tab.

**고친 것** — 붙여넣기를 기다리는 사이 편집 내용이 바뀌었다가 원래 값으로 돌아와도 이전 붙여넣기가 적용되지 않아요. SQL 편집기에서 대상을 바꾸면 이전 대상의 자동완성 후보가 늦게 도착해도 표시하지 않아요. A pending paste is discarded if you edit a value and then change it back. After you switch targets in the SQL editor, late autocomplete suggestions from the previous target are discarded too. 900×560 크기의 창에서도 긴 제목이 검색이나 창 제어 버튼을 가리지 않아요. Long titles no longer cover search or window controls in a 900×560 window.

**알아 둘 점**
- 기존 키 편집, 메모리 분석, 노드 연결 구조 보기, 메시징은 후속 버전에서 확장할 예정이에요. SQL Server 한 연결에서 여러 데이터베이스를 오가는 화면도 이후에 제공할 예정이에요.
- Editing existing keys, memory analysis, topology views, messaging and switching between databases within a SQL Server connection are planned for future releases.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.15.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.15.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
