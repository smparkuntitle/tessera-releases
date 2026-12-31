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
  최신 버전 <b>v0.25.0</b> · 2027-01-01 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.25.0/Tessera-macOS-0.25.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 탑재 Mac용</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.25.0/Tessera-Windows-setup-0.25.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.25.0/Tessera-Windows-offline-setup-0.25.0.exe">폐쇄망용 설치 파일 내려받기</a></sub>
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
- 스키마를 비교하고 SQL*Plus, sqlcmd 또는 Tessera 편집기용 DDL을 내보내세요. CSV·TSV·XLSX를 가져올 때는 파일을 배경에서 읽고 도중에 취소할 수 있어요. 열을 옮기거나 숨긴 결과는 CSV·TSV·INSERT·JSON으로, 편집을 저장한 결과는 CSV·TSV로 더 빠르게 내보낼 수 있어요.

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

## 이번 버전 v0.25.0

스키마 비교와 마이그레이션 화면을 처음부터 다시 다듬었어요. 라이브 연결·DB·스키마 드롭다운, 변경 중심 3열 트리, 합성 DDL·구문 강조 비교, 접이식 SQL 서랍과 실전 마이그레이션 SQL 확대를 담았어요.

<details>
<summary>변경 사항 펼쳐 보기</summary>

**좋아진 것**
- 비교 대상 선택과 바로 열기: 연결, 데이터베이스, 스키마를 드롭다운으로 고르고 같은 서버의 다른 데이터베이스끼리도 비교할 수 있어요. 사이드바 우클릭 메뉴와 명령 팔레트에서 바로 비교 화면을 열고, 무관한 연결이 끊겨도 현재 비교 결과는 그대로 유지돼요.
- 변경 중심 3열 트리와 넓은 작업 화면: 처음 화면에서 같은 객체는 숨기고 바뀐 항목만 먼저 보여 주며, 테이블 상태에 하위 변경을 함께 표시해요. 상단 도구막대를 줄이고 하단 SQL 서랍을 접고 펼 수 있게 바꿔 `1280×800` 기준 작업 영역을 크게 넓혔어요.
- 합성 DDL과 구문 강조 비교: 테이블도 원시 카탈로그 대신 합성 `CREATE TABLE` DDL로 보고, 6개 DB의 컬럼 속성을 한국어·영어 라벨로 비교해요. `DDL 비교`는 구문 강조와 변경 줄만 보기를 지원하고, 한쪽이 없는 객체는 빈 열을 접어 긴 정의를 넓게 보여 줘요.
- SQL 서랍, 양방향 이동과 위험 확인 창: 펼친 SQL 서랍에서 줄 번호, 구문 강조, 위험 줄 빨간 표시를 확인하고 트리와 SQL 줄 사이를 클릭해 오갈 수 있어요. 선행 작업이 빠지면 단추 한 번으로 함께 선택하고, 위험 SQL은 트리가 보이는 확인 창에서 승인한 뒤 전달해요.
- 실전 마이그레이션 SQL 확대: `UUID`, `JSONB`, `TIMESTAMPTZ`, `NUMERIC`, `ENUM`, 기본값, 자동 증가와 선택형 `ALTER COLUMN`·`DROP` 생성을 넓혔어요. Oracle `IDENTITY` 내부 시퀀스 이름 차이와 SQLite 세션의 열 삭제 제한도 함께 고쳤어요.
- 좁은 창·대비·호스트 보호 다듬기: 좁은 창이나 130% 확대 화면에서는 목록과 상세를 탭으로 전환해 반영 체크박스와 단추가 잘리지 않게 했고, 비활성 내보내기 단추 대비를 통일했어요. 이름을 비워 만든 연결의 자동 호스트 이름은 SQL 주석과 기본 파일명에서 빼요.

**알아 둘 점**
- 비교 화면은 대상 데이터베이스에 SQL을 자동으로 실행하지 않으며, 복사·`.sql` 저장·대상 DB 새 탭 열기로만 전달해요. 뷰·시퀀스 생성, `CASCADE` 삭제, 정렬 규칙이 다른 컬럼과 이름 충돌 객체는 계속 수동 검토로 남겨 둬요.
- 외부 도구나 다른 세션에서 실행한 DDL 변경은 자동 감지하지 않으므로 필요할 때 [다시 비교]로 최신 상태를 확인하세요. ClickHouse는 비교와 상세 조회만 지원하며 마이그레이션 SQL은 생성하지 않아요.

</details>

[업데이트 노트](CHANGELOG.md)

## 설치와 업데이트

Tessera는 공식 배포 저장소에서 새 버전을 확인해요. 업데이트를 선택하면 파일을 내려받고 서명을 검증해요. 검증이 끝나면 [다시 시작하여 적용]을 누르세요. 이 서명은 운영체제의 게시자 인증과 별개라 처음 설치할 때 경고가 나타날 수 있어요. 위의 공식 링크에서 받은 파일인지 먼저 확인하세요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.25.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 앱을 열 때 Gatekeeper가 개발자를 확인할 수 없다고 알리면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안**에서 **그래도 열기**를 누르고 **열기**를 선택해요.

</details>

<details>
<summary><b>Windows</b>에서 설치할 때</summary>

1. Edge에서 다운로드 경고가 뜨면 **⋯ › 유지 › 그래도 계속**을 선택해요.
2. `Tessera-Windows-setup-0.25.0.exe`를 실행해요. 관리자 권한은 필요 없어요.
3. SmartScreen의 PC 보호 안내가 뜨면 **추가 정보 › 실행**을 선택해요.
4. 폐쇄망에서는 `Tessera-Windows-offline-setup-0.25.0.exe`를 옮겨서 설치해요. 업데이트할 때도 새 버전의 폐쇄망용 설치 파일을 실행하세요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 내장 · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · 영어</td></tr>
</table>
