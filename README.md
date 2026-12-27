**한국어** · [English](README.en.md)

<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Tessera 로고">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>데이터베이스와 인메모리 저장소를 한 앱에서 다루는 네이티브 데스크톱 클라이언트</b><br>
  Oracle 11.2 이상 · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 내장 · ClickHouse · Redis · Valkey · Memcached
</p>

<p align="center">
  최신 버전 <b>v0.21.0</b> · 2026-12-27 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.21.0/Tessera-macOS-0.21.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 탑재 Mac용</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.21.0/Tessera-Windows-setup-0.21.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.21.0/Tessera-Windows-offline-setup-0.21.0.exe">폐쇄망용 설치 파일 내려받기</a></sub>
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/preview-dark.webp">
    <img src="assets/preview-light.webp" width="880" alt="연결 목록과 SQL 편집기, 주문 조회 결과 표">
  </picture><br>
  <sub>연결을 선택하고 SQL을 실행하면 같은 창에서 결과를 볼 수 있어요.</sub>
</p>

## 주요 기능

### 운영 안전장치

- 운영 연결은 빨간색으로 표시하고 읽기 전용 연결에서는 쓰기를 막아요. 변경 확인 창에서 주석을 포함한 전체 SQL을 펼쳐 보세요. `WHERE` 없는 `UPDATE`·`DELETE`는 필요할 때 영향 행 수를 셀 수 있어요.
- 쿼리 이력과 오류 알림에서 자격 증명을 가려요. CSV·TSV 내보내기에는 스프레드시트 수식 방어 옵션이 있고, 자동 업데이트는 설치 전에 서명을 검증해요.

### 빠른 조회와 시간 측정

- PostgreSQL은 표시 행 수 상한이 있고 바인드 변수가 없는 조회에서 서버 요청을 줄여요. 결과 하단의 [총]을 누르면 추가 요청 없이 [조회]와 [화면]에 걸린 시간을 따로 확인할 수 있어요.
- 실행 중인 `EXPLAIN`이나 `EXPLAIN ANALYZE`는 중지를 요청할 수 있어요. 내장 SQLite 3.55.0은 방어 모드로 실행해요.

### 결과 편집과 비교, 데이터 이동

- 셀 뷰어와 행 상세 폼에서 여러 줄 글과 JSON 원문을 편집하세요. 셀을 우클릭하면 특정 값이나 NULL을 제외하거나 선택한 값을 SQL `IN` 목록으로 복사할 수 있어요.
- 결과 표에서 셀을 직접 고치고 변경 내용을 검토하세요. [SQL 복사]는 연결한 데이터베이스의 문법을 따르고, [비교]는 새로고침 전에도 저장한 값을 반영해요.
- 스키마를 비교하고 SQL*Plus, sqlcmd 또는 Tessera 편집기용 DDL을 내보내세요. CSV·TSV·XLSX를 가져올 때는 파일을 배경에서 읽고 도중에 취소할 수 있어요. 열을 옮기거나 숨긴 결과와 편집을 저장한 결과도 CSV·TSV로 더 빠르게 내보낼 수 있어요.

### 인메모리 워크벤치

- Redis와 Valkey의 키를 탐색하고 큰 키와 핫 키를 살펴보세요. Memcached는 정확한 키로 조회하고 메모리 분석에서 슬랩별 사용량을 확인할 수 있어요.
- 명령 콘솔과 실시간 모니터링을 같은 탭에서 오갈 수 있어요. 운영 환경이거나 환경을 알 수 없으면 검색어와 핫 키·메모리 분석의 키 이름을 자동으로 가려요.

<details>
<summary><b>화면 더 보기</b> · 결과 편집, 메모리 분석, 변경 확인</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/preview-edit-dark.webp">
    <img src="assets/preview-edit-light.webp" width="880" alt="수정한 셀과 삭제할 행이 표시된 결과 표">
  </picture><br>
  <sub>저장하기 전에 바꾼 셀과 지울 행을 함께 검토하세요.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/v0200-kv-timing-ux.webp">
    <img src="assets/v0200-kv-timing-ux-light.webp" width="880" alt="메모리 분석의 큰 키 목록과 하단의 소요 시간">
  </picture><br>
  <sub>큰 키를 살펴보면서 엔진 응답과 화면 표시에 걸린 시간을 따로 확인하세요.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/v0201-change-confirm.webp">
    <img src="assets/v0201-change-confirm-light.webp" width="880" alt="운영 연결의 변경 확인 창에 펼친 SQL과 주석">
  </picture><br>
  <sub>요약에 보이지 않는 주석과 조건까지 확인한 뒤 실행하세요.</sub>
</p>

</details>

## 이번 버전 v0.21.0

셀에서 여러 줄 글과 JSON 원문을 편집하고, 열 이름으로 표를 찾아보세요. 닫은 SQL 탭을 다시 열 수 있고, 결과 비교와 가져오기, 내보내기도 빨라졌어요.

<details>
<summary>변경 사항 펼쳐 보기</summary>

**새로 생긴 것**
- 셀 뷰어와 행 상세 폼에서 여러 줄 글과 JSON 원문을 편집할 수 있어요. [적용]을 누른 뒤 저장 전에 변경 내용을 검토하세요.
- SQL 편집기에서 표나 뷰 이름에 커서를 놓고 `F12`를 누르거나 우클릭 메뉴로 해당 객체를 여세요. SQL Server에서 다른 데이터베이스를 명시하면 현재 데이터베이스의 동명 표를 열지 않아요. 객체 검색에서 [열 이름]으로 전환하면 해당 열이 있는 표나 뷰를 찾아 [데이터 보기]로 내용을 확인할 수 있어요. SQLite에서는 읽을 수 없는 뷰를 건너뛰어요. ClickHouse에서는 두 기능을 쓸 수 없어요.
- 셀을 우클릭해 [이 값 제외], [NULL만 보기], [NULL 제외]로 현재 결과를 걸러 보세요. [이 값 제외]는 NULL도 숨겨요. 선택한 값은 연결한 데이터베이스의 문법에 맞는 SQL `IN` 목록으로 복사할 수 있어요.
- `⌘⇧T` 또는 `Ctrl+Shift+T`를 누르거나 명령 팔레트에서 [닫은 탭 다시 열기]를 고르면 마지막에 닫은 SQL 탭부터 다시 열려요. 메모리에 최근 10개까지 SQL 합계 8 MiB 한도로 보관해요. 연결 프로필의 엔진이 바뀌었다면 연결을 해제한 상태로 열어요.
- 정보 창에서 [변경 내역 보기]를 누른 뒤 [바뀐 것] 위쪽에서 [한국어] 또는 [English]를 고르세요. 앱 언어는 그대로 두고 노트만 다른 언어로 읽을 수 있어요.

**좋아진 것**
- CSV·TSV로 내보낼 때 행 값을 복제하지 않고 바로 써서 메모리를 덜 자주 할당해요. 내보내기 시간은 열을 옮기거나 숨긴 결과에서 약 48\~59%, 열 순서를 유지한 채 편집을 저장한 결과에서 약 9\~22% 줄었어요.
- 대소문자와 앞뒤 공백을 무시하고 결과를 비교할 때 글 키를 반복해서 변환하고 해시를 구하는 일을 줄였어요. 10만 행 비교 시간이 글 키에서 약 54\~58%, 여러 형식이 섞인 키에서 약 37% 줄었어요.
- 탭 바를 그릴 때마다 탭 목록을 한 번만 만들고 그룹 색인을 재사용해요. 탭 200개를 열어 둔 상태에서 탭 전환과 메뉴 정렬에 걸리는 시간이 약 54\~55% 줄었어요.
- 가져올 때 Upsert 중복 키를 색인으로 찾고 일반 CSV는 구간별로 복사해요. 10만 행에서 중복 키 확인 시간은 약 92\~98%, 일반 CSV 준비 시간은 약 80% 줄었어요. 두 수치는 가져오기 전 로컬 준비 단계만 잰 값이에요. [묶음(행)] 칸을 비워 두면 기본값을 써요. PostgreSQL은 열 수에 맞춰 최대 1,000행씩 보내고 오류를 건너뛸 때는 기본 500행을 유지해요. 열이 3개인 표에 10만 행을 가져올 때 왕복 횟수는 약 절반으로 줄었고 가져오기 시간은 약 28\~43% 짧아졌어요(추가 지연 0\~20 ms).
- Oracle에서 소유자별로 외래 키를 묶어 읽고 열 수가 적은 조회는 결과를 미리 받아요. 캐시가 채워져 있고 왕복마다 지연을 20\~50 ms 더한 조건에서 외래 키나 `NOT NULL` 제약이 많은 표의 개별 상세 조회 시간이 약 42\~50% 줄었어요. 지연이 짧으면 전체 상세는 전보다 더 걸릴 수 있어요. 공유 풀을 비운 직후 처음 전체 상세로 전환할 때도 더 걸릴 수 있어요.

**고친 것**
- 단일 결과를 `INSERT`로 복사하거나 내보낼 때 MySQL에서 백슬래시가 보존돼요. PostgreSQL에서는 백슬래시를 이스케이프하고 바이너리 값을 `decode`로 써요. MySQL 편집 SQL을 복사할 때는 백슬래시가 든 `WHERE` 키를 16진수로 써서 정렬 규칙이 서로 다를 때 생기던 오류를 막았어요.
- 쿼리 이력에서 MySQL `AES_ENCRYPT`와 `AES_DECRYPT` 호출의 문자열 인자를 가려요. 호출 밖에서 이름이 비슷한 식별자는 그대로 보여 줘요.
- PostgreSQL 불리언 바인드 값의 변환 방식을 하나로 통일했어요. 로컬 필터가 `2^53`을 넘는 큰 정수를 구분하고, 소수 초가 있는 일시와 `NaN`·무한대도 화면에 표시된 값에 맞춰 비교해요.

**알아 둘 점**
- 닫은 SQL 탭은 메모리에만 최근 10개, SQL 합계 8 MiB까지 남아요. 한도를 넘으면 오래된 탭부터 지우고 앱을 종료하면 모두 사라져요.
- Oracle 공유 풀을 비운 직후 표를 펼치고 전체 상세로 전환하면 서버가 문장을 처음 분석하는 데 시간이 더 들 수 있어요. 이 비용은 문장마다 처음 한 번 들어요.
- 일시 열에서 [이 값으로 필터]를 쓰면 화면에 보이는 초 단위로 비교해요. 10만 행에서는 시간이 더 걸릴 수 있어요. 2만 행을 넘으면 배경에서 처리해요.
- MySQL `AES_ENCRYPT`와 `AES_DECRYPT`는 이력에서 호출 괄호 안의 리터럴도 키와 함께 가려요. 실행하는 SQL은 바뀌지 않아요.

</details>

[업데이트 노트](CHANGELOG.md)

## 설치와 업데이트

Tessera는 공식 배포 저장소에서 새 버전을 확인해요. 업데이트를 선택하면 파일을 내려받고 서명을 검증해요. 검증이 끝나면 [다시 시작하여 적용]을 누르세요. 이 서명은 운영체제의 게시자 인증과 별개라 처음 설치할 때 경고가 나타날 수 있어요. 위의 공식 링크에서 받은 파일인지 먼저 확인하세요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.21.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 앱을 열 때 Gatekeeper가 개발자를 확인할 수 없다고 알리면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안**에서 **그래도 열기**를 누르고 **열기**를 선택해요.

</details>

<details>
<summary><b>Windows</b>에서 설치할 때</summary>

1. Edge에서 다운로드 경고가 뜨면 **⋯ › 유지 › 그래도 계속**을 선택해요.
2. `Tessera-Windows-setup-0.21.0.exe`를 실행해요. 관리자 권한은 필요 없어요.
3. SmartScreen의 PC 보호 안내가 뜨면 **추가 정보 › 실행**을 선택해요.
4. 폐쇄망에서는 `Tessera-Windows-offline-setup-0.21.0.exe`를 옮겨서 설치해요. 업데이트할 때도 새 버전의 폐쇄망용 설치 파일을 실행하세요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 내장 · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · 영어</td></tr>
</table>
