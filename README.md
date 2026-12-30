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
  최신 버전 <b>v0.24.0</b> · 2026-12-31 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.24.0/Tessera-macOS-0.24.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 탑재 Mac용</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.24.0/Tessera-Windows-setup-0.24.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.24.0/Tessera-Windows-offline-setup-0.24.0.exe">폐쇄망용 설치 파일 내려받기</a></sub>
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

## 이번 버전 v0.24.0

다중 데이터베이스 즉시 실행, 기본 조회 스키마 고정, Valkey·Redis 멀티라인 쿼리창, 확장 스키마 비교·선택형 마이그레이션, 상용 IDE 편집·복사 도구와 큰 `BLOB` 검색 성능 개선을 담았어요.

<details>
<summary>변경 사항 펼쳐 보기</summary>

**좋아진 것**
- 다중 데이터베이스 실행: 한 데이터소스에 데이터베이스가 여러 개 있을 때 연결 설정을 다시 열지 않고 대상만 바꿔 바로 쿼리를 실행할 수 있어요(PostgreSQL, 다중 데이터베이스 옵션을 켠 SQL Server).
- 기본 조회 스키마 고정: 연결이나 데이터베이스별로 기본 조회 스키마를 고정하면 도구막대·사이드바·자동완성·F12 정의 이동이 해당 스키마에 맞춰 동작해요.
- Valkey·Redis 멀티라인 쿼리창: 일반 쿼리창처럼 여러 줄 명령을 입력·실행하고, 쓰기·위험 명령은 검토·승인 뒤 실행하며 닫은 탭과 이전 세션을 복원해요.
- 확장 스키마 비교와 선택형 마이그레이션: 표·열·제약·인덱스를 계층 트리로 보고 트리거·루틴·열 속성·줄 단위 비교와 선택한 작업의 마이그레이션 SQL 복사·`.sql` 저장·대상 DB 새 탭 열기를 지원해요.
- 결과 복사·세로 비교·이름 바인드·이력 고정: 결과 표에서 JSON·`SQL WHERE`·`SQL UPDATE` 복사와 2개에서 16개 행 세로 비교(차이만 보기)를 지원하고, 이중 중괄호로 이름을 감싸 쓰는 값 바인드(ClickHouse 제외)와 실행 기록 고정 필터·가린 SQL 새 탭 확인을 추가했어요.
- 큰 `BLOB` 검색 스크롤 성능 개선: 검색을 켠 64 KiB `BLOB` 192행 macOS 합성 시험에서 새 구간 첫 그리기가 10배 이상 빨라졌어요(앞쪽 일치 94.6 ms에서 1.47 ms, 끝까지 스캔 87.4 ms에서 4.62 ms).

**알아 둘 점**
- Valkey·Redis 쿼리창은 단독 서버 기준으로 검증했고 전체 스캔(`KEYS`·`HGETALL`·`SMEMBERS`·`LRANGE` 전체)은 차단하고 `SCAN`·범위 조회를 안내해요. 스키마 마이그레이션에서 뷰·시퀀스 생성, 문자형 기본값, 표·뷰·루틴·시퀀스 삭제는 SQL을 만들지 않고 수동 검토로 남겨 둬요.
- 성능 수치는 서버 응답과 실제 화면 출력 완료를 뺀 macOS 헤드리스 합성 시험 결과이며, `BLOB` 검색 개선 폭은 일치 위치와 자료 크기에 따라 달라질 수 있어요.

</details>

[업데이트 노트](CHANGELOG.md)

## 설치와 업데이트

Tessera는 공식 배포 저장소에서 새 버전을 확인해요. 업데이트를 선택하면 파일을 내려받고 서명을 검증해요. 검증이 끝나면 [다시 시작하여 적용]을 누르세요. 이 서명은 운영체제의 게시자 인증과 별개라 처음 설치할 때 경고가 나타날 수 있어요. 위의 공식 링크에서 받은 파일인지 먼저 확인하세요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.24.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 앱을 열 때 Gatekeeper가 개발자를 확인할 수 없다고 알리면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안**에서 **그래도 열기**를 누르고 **열기**를 선택해요.

</details>

<details>
<summary><b>Windows</b>에서 설치할 때</summary>

1. Edge에서 다운로드 경고가 뜨면 **⋯ › 유지 › 그래도 계속**을 선택해요.
2. `Tessera-Windows-setup-0.24.0.exe`를 실행해요. 관리자 권한은 필요 없어요.
3. SmartScreen의 PC 보호 안내가 뜨면 **추가 정보 › 실행**을 선택해요.
4. 폐쇄망에서는 `Tessera-Windows-offline-setup-0.24.0.exe`를 옮겨서 설치해요. 업데이트할 때도 새 버전의 폐쇄망용 설치 파일을 실행하세요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 내장 · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · 영어</td></tr>
</table>
