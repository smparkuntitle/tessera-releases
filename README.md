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
  최신 버전 <b>0.19.0</b> · 2026-12-23 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.0/Tessera-macOS-0.19.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.0/Tessera-Windows-setup-0.19.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.0/Tessera-Windows-offline-setup-0.19.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.19.0

새 연결 창에서 데이터베이스와 인메모리 저장소를 한 번에 검색하세요. 결과 표에서 셀을 골라 값의 분포를 살펴보고, 다른 연결의 표로 데이터를 바로 복사할 수 있어요. Search databases and in-memory stores in one place. Select cells to explore their distribution, or copy a table directly to another connection.

**새로 생긴 것**
- 사이드바에서 [연결 추가]를 누르면 공식 아이콘과 함께 데이터베이스 7종과 인메모리 저장소 3종이 보여요. 이름을 입력해 검색하거나 방향키로 이동한 뒤 `Enter`로 선택하세요.
- Choose Add connection in the sidebar to see 7 databases and 3 in-memory stores with their official icons. Type a name to filter the list or use the arrow keys, then press `Enter` to select an engine.
- Redis, Valkey, Memcached 연결 설정을 [일반], [SSH 터널], [TLS / mTLS], [고급 · 마스킹] 4개 탭으로 나눴어요. 호스트와 포트는 같은 줄에서 입력하고, 저장하기 전에 연결을 테스트할 수 있어요.
- Redis, Valkey and Memcached connections now have 4 tabs for General, SSH tunnel, TLS / mTLS and Advanced · Masking. Enter the host and port on the same line and test the connection before saving.
- 사이드바의 16px 아이콘과 창 상단의 연결 표시로 사용 중인 엔진을 구분하세요. 연결을 오른쪽 클릭하거나 `Shift+F10`을 누르고 [접속 정보]를 선택하면 주소를 복사하거나 연결 설정을 편집할 수 있어요.
- Identify the engine by its 16 px icon in the sidebar and the connection chip at the top of the window. Right-click a connection or press `Shift+F10` and choose Connection details to copy the endpoint or edit the connection.
- 결과 표에서 셀을 선택하면 아래에 합계, 평균, 최솟값, 최댓값과 고유값 개수가 표시돼요. 한 열의 값이 어느 구간에 몰려 있는지 보려면 [분포 보기]를 누르세요.
- Select cells in a result grid to see the sum, average, minimum, maximum and distinct count below the grid. Choose Show distribution to see where values in a column cluster.
- 표를 오른쪽 클릭하고 [다른 연결로 복사…]를 선택하세요. 열려 있는 연결의 기존 표를 고르고 열을 맞추면 중간 파일 없이 데이터를 옮길 수 있어요. 행을 추가하거나 키가 같은 행을 갱신하고, 오류가 나면 되돌릴지 해당 행을 건너뛸지 정할 수 있어요.
- Right-click a table and choose Copy to Another Connection. Pick an existing table on an open connection and map the columns to transfer data without an intermediate file. Append rows or update matching keys, and choose whether to roll back on error or skip rejected rows.

**좋아진 것**
- Apple M4에서 키 5,000개로 폴더 트리를 처음 만드는 시간의 중앙값이 0.18.0의 0.286 ms에서 이번 후보의 0.113 ms로 60.5% 줄었어요.
- On an Apple M4, median time to build the folder tree for 5,000 keys fell by 60.5%, from 0.286 ms in 0.18.0 to 0.113 ms in this candidate.
- 같은 키를 목록에 추가하는 시간의 중앙값은 0.321 ms에서 0.080 ms로 75.0% 줄었어요. 관측한 차이는 같은 버전끼리 비교한 A/A 변동폭을 넘었지만, A/A 측정 자체의 편차가 커서 이 수치는 참고용이에요.
- Median time to add the same keys to the list fell by 75.0%, from 0.321 ms to 0.080 ms. The difference exceeded the variation in our same-version A/A comparison, but that comparison was too noisy to confirm a repeatable gain.
- 0.17.0과 비교한 후보 빌드에서 한글 검색 시간의 중앙값은 1만 셀에서 20.346%, 10만 셀에서 20.150% 줄었어요. 10만 셀 숫자 검색은 0.17.0보다 62.0%, 0.18.0보다 62.9% 짧았어요. 100만 셀 한글 검색에서는 일관된 단축을 확인하지 못했어요.
- Compared with 0.17.0, median Korean text search time in a candidate build fell by 20.346% across 10,000 cells and 20.150% across 100,000 cells. Numeric search across 100,000 cells took 62.0% less time than in 0.17.0 and 62.9% less than in 0.18.0. We found no consistent improvement for Korean text across 1,000,000 cells.
- Oracle 스키마 비교용 시험 데이터에서 양쪽 카탈로그 행을 수집해 스키마를 만드는 시간의 중앙값이 0.18.0의 2.633 ms에서 1.729 ms로 34.3% 줄었어요. 서버 응답을 기다리는 시간은 제외했어요.
- In a benchmark using sample Oracle catalog rows, building both schemas for comparison took a median of 1.729 ms, down 34.3% from 2.633 ms in 0.18.0. This excludes time waiting for the server.
- 서로 다른 SQLite 파일 사이에서 10만 행을 직접 복사하는 데 159.9 ms, CSV로 내보내고 다시 가져오는 데 303.5 ms가 걸렸어요. 직결 복사가 47.3% 짧았어요. 별도 측정에서는 각각 133.3 ms와 246.3 ms로 45.9% 짧았어요.
- Copying 100,000 rows directly between separate SQLite files took 159.9 ms, 47.3% less time than the 303.5 ms for CSV export and import. A separate run took 133.3 ms and 246.3 ms respectively, a 45.9% reduction.
- Release 빌드에서 두 테마의 브랜드 아이콘 20개를 미리 그리는 데 새 프로세스 5회 중앙값으로 3.56 ms가 걸렸어요. 캐시에서 다시 읽을 때 측정한 최대 단일 할당은 0 B였어요.
- In a Release build, pre-rendering the 20 brand icon slots across both themes took a median of 3.56 ms over 5 fresh processes. The largest allocation measured on a cached lookup was 0 B.
- 문서를 처음 수정할 때 한 번 동기화한 뒤에는 일반 타건 때마다 탭 정보를 다시 맞추지 않아요. 일반 입력 20회와 별도 1회 시험에서 모두 `BINDING_SYNCS == 0`을 확인했어요.
- After the first edit syncs the tab state, ordinary keystrokes no longer repeat that work. Both a 20-keystroke test and a separate 1-keystroke test recorded `BINDING_SYNCS == 0`.

**고친 것** — SQLite나 PostgreSQL에서 SQL Server의 `varbinary` 열로 복사할 때 `NULL`과 바이너리 값을 함께 저장해도 형식 오류가 나지 않도록 고쳤어요. Fixed a type error when copying a mix of `NULL` and binary values from SQLite or PostgreSQL into a SQL Server `varbinary` column. 분포 그래프에서 구간 이름의 길이가 달라도 개수가 같은 막대는 높이가 같도록 고쳤어요. Bars with equal counts now have the same height even when their labels differ in length. 세션 모니터 위에 대화 상자가 열려 있는 동안 자동 새로 고침을 멈춰요. Oracle에서는 세션 목록을 읽을 수 있다는 사실만으로 제어 권한이 있다고 판단하지 않아요. Session Monitor pauses automatic refresh while a dialog is open. On Oracle, permission to read the session list alone no longer counts as permission to control sessions.

**알아 둘 점**
- 세션 모니터에서 다른 세션의 쿼리를 취소하거나 세션을 종료하는 기능은 이번 버전에서도 비활성 상태예요.
- Canceling another session’s query and terminating a session remain disabled in this version of Session Monitor.
- 같은 SQLite 파일 안에서는 표를 복사할 수 없고, 읽기 전용 연결과 ClickHouse는 대상으로 쓸 수 없어요. 복사 결과가 미확정으로 나오면 대상 표를 먼저 확인하세요. Tessera는 이때 자동으로 다시 보내지 않아요.
- Table copy cannot target the same SQLite file, a read-only connection or ClickHouse. If the commit outcome is unknown, check the destination table first. Tessera does not retry automatically.
- Windows에서 SQLite에 연결하고 마지막 입력 후 최소 12초를 기다린 뒤 유휴 상태를 65초씩 측정했어요. 두 버전을 번갈아 측정한 실제 대기 시간은 24.2~25.2초였어요. 이번 후보는 편집기에 포커스가 있을 때와 없을 때 각각 3회, 총 6회 모두 VSync 깨어남이 0회, UI 스레드 깨어남이 0회였고 화면은 0 fps였어요.
- We waited at least 12 seconds after the last input before measuring 65 seconds of idle time on Windows with SQLite connected. Actual waits across alternating runs of both versions were 24.2–25.2 seconds. In all 6 runs of this candidate, 3 each with and without editor focus, we recorded 0 VSync wakeups, 0 UI thread wakeups and 0 fps.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.19.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.19.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
