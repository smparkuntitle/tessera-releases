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
  최신 버전 <b>v0.22.0</b> · 2026-12-27 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.22.0/Tessera-macOS-0.22.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 탑재 Mac용</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.22.0/Tessera-Windows-setup-0.22.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.22.0/Tessera-Windows-offline-setup-0.22.0.exe">폐쇄망용 설치 파일 내려받기</a></sub>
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

## 이번 버전 v0.22.0

일시 열의 필터와 시각 검색, 값이 몇 가지뿐인 일시 열의 정렬이 빨라졌어요. 열을 옮기거나 숨긴 결과의 `INSERT`·JSON 내보내기와 SQL Server 결과 수신 처리도 더 가벼워졌어요.

<details>
<summary>변경 사항 펼쳐 보기</summary>

**좋아진 것**
- 일시 열에서 [이 값으로 필터]와 [이 값 제외]로 거르는 시간이 Windows에서 약 88\~91%, macOS에서 약 66\~70% 줄었어요. Windows 시험 PC에서 [이 값으로 필터]는 2만 행이 25.3 ms에서 2.4 ms로, 10만 행이 127.9 ms에서 14.3 ms로 줄었어요. 화면을 그리는 시간은 뺀 값이에요.
- 값이 몇 가지뿐인 일시 열은 10만 행 정렬 시간이 Windows에서 약 74%, macOS에서 약 30% 줄었어요. `HH:mm:ss` 형식의 시각으로 10만 행 일시 열을 검색하는 시간도 Windows에서 약 55%, macOS에서 약 53% 줄었어요. 비어 있는 필터 칸은 불필요한 열 형식 추론을 건너뛰어요.
- 열을 옮기거나 숨긴 결과와 편집을 저장한 결과를 `INSERT`나 JSON으로 내보낼 때 행 값을 복제하지 않고 바로 써서 메모리 할당을 크게 줄였어요. macOS에서 10만 행·20열 기준 내보내기 시간이 열을 옮기거나 숨긴 `INSERT`는 약 41\~42%, 열을 옮긴 JSON은 약 38% 줄었어요. 일시 값이 반복되는 열을 JSON으로 내보낼 때도 중간 문자열과 반복 변환을 줄여 내보내기 시간이 약 29% 줄었어요.
- SQL Server 조회 결과를 행 값으로 바꿀 때 행마다 임시 목록을 만들지 않고 날짜·시각 문자열을 바로 써요. macOS 오프라인 10만 행·20열 변환 시간은 날짜·시각 열이 없는 결과에서 약 49%, 1열에서 약 45%, 20열 모두 날짜·시각 열인 결과에서 약 68%, `DATETIMEOFFSET` 20열에서 약 29% 줄었어요. 시험용 SQL Server TLS 10만 행·20열 전체 수신 시간도 날짜·시각 열이 20개인 조회에서 약 41% 짧아졌어요.

**알아 둘 점**
- 서로 다른 일시가 많은 열은 정렬이 전보다 약 2\~5% 더 걸릴 수 있어요. 10만 행에서 macOS는 약 0.3 ms, Windows는 약 3\~4 ms 차이예요.
- 날짜·시각 열이 없거나 적은 SQL Server 조회는 전체 수신 시간이 전과 비슷할 수 있어요. 날짜·시각 열이 없는 시험에서는 약 3% 더 걸렸어요.

</details>

[업데이트 노트](CHANGELOG.md)

## 설치와 업데이트

Tessera는 공식 배포 저장소에서 새 버전을 확인해요. 업데이트를 선택하면 파일을 내려받고 서명을 검증해요. 검증이 끝나면 [다시 시작하여 적용]을 누르세요. 이 서명은 운영체제의 게시자 인증과 별개라 처음 설치할 때 경고가 나타날 수 있어요. 위의 공식 링크에서 받은 파일인지 먼저 확인하세요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.22.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 앱을 열 때 Gatekeeper가 개발자를 확인할 수 없다고 알리면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안**에서 **그래도 열기**를 누르고 **열기**를 선택해요.

</details>

<details>
<summary><b>Windows</b>에서 설치할 때</summary>

1. Edge에서 다운로드 경고가 뜨면 **⋯ › 유지 › 그래도 계속**을 선택해요.
2. `Tessera-Windows-setup-0.22.0.exe`를 실행해요. 관리자 권한은 필요 없어요.
3. SmartScreen의 PC 보호 안내가 뜨면 **추가 정보 › 실행**을 선택해요.
4. 폐쇄망에서는 `Tessera-Windows-offline-setup-0.22.0.exe`를 옮겨서 설치해요. 업데이트할 때도 새 버전의 폐쇄망용 설치 파일을 실행하세요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 내장 · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · 영어</td></tr>
</table>
