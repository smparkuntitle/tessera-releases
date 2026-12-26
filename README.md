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
  최신 버전 <b>v0.20.1</b> · 2026-12-26 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.1/Tessera-macOS-0.20.1.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 탑재 Mac용</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.1/Tessera-Windows-setup-0.20.1.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.1/Tessera-Windows-offline-setup-0.20.1.exe">폐쇄망용 설치 파일 내려받기</a></sub>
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

- 결과 표에서 셀을 직접 고치고 변경 내용을 검토하세요. [SQL 복사]는 연결한 데이터베이스의 문법을 따르고, [비교]는 새로고침 전에도 저장한 값을 반영해요.
- 스키마를 비교하고 SQL*Plus, sqlcmd 또는 Tessera 편집기용 DDL을 내보내세요. CSV·TSV·XLSX를 가져올 때는 파일을 배경에서 읽고 도중에 취소할 수 있어요. 편집을 저장한 결과는 열을 옮기거나 숨기지 않았다면 더 빠르게 내보낼 수 있어요.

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

## 이번 버전 v0.20.1

연결과 파일 처리의 안전장치를 보강했어요. 읽기 전용 연결의 판별과 MySQL 인증서 확인이 더 엄격해졌고, 변경 문장을 실행하기 전에 SQL 전체를 펼쳐 볼 수 있어요. CSV·TSV로 내보낼 때는 스프레드시트 수식 방어를 고를 수 있어요. PostgreSQL 조회와 가져오기, 저장한 값이 있는 결과의 복사와 내보내기에서 반복 작업도 줄였어요.

<details>
<summary>변경 사항 펼쳐 보기</summary>

**새로 생긴 것**
- 결과나 표를 CSV·TSV로 내보낼 때 [스프레드시트 수식 방어]를 켤 수 있어요. 수식으로 읽힐 수 있는 셀 앞에 작은따옴표(`'`)를 붙이므로 그 셀은 원본과 값이 달라져요. 기본값은 꺼짐이에요. 끈 채로 내보내거나 결과를 CSV·TSV로 복사하면 해당하는 셀이 몇 개인지 알려 줘요.
- 변경 문장을 실행하기 전에 뜨는 확인 창에서 [전체 SQL 보기]를 누르면 요약에 다 나오지 않은 SQL을 주석까지 볼 수 있어요. [전체 SQL 접기]를 누르면 요약으로 돌아가요. 요약은 맨 앞의 주석을 건너뛰고 실제로 실행할 첫 줄을 보여 줘요.

**좋아진 것**
- SQL 결과 하단의 [총] 시간을 누르면 열리는 상세 내역과 인메모리 화면의 시간 도움말에서 긴 설명을 걷어 내고, 크기를 내용에 맞게 줄였어요.
- PostgreSQL에서 표시 행 수 상한이 있고 바인드 변수가 없는 조회는 서버와 주고받는 횟수를 줄였어요. 많은 행을 가져올 때는 같은 `INSERT` 문을 한 번만 준비해 다시 써요.
- Oracle 서버에 캐시가 없을 때 사이드바에서 표를 처음 펼치면 열과 키를 더 빨리 가져와요. 그 뒤로는 외래 키나 `NOT NULL` 제약이 많은 표를 펼칠 때 전보다 더 걸릴 수 있어요.
- 가져오기 창은 파일을 배경에서 읽어요. 읽는 도중에 창을 닫거나 다른 파일을 고르면 앞서 하던 읽기를 멈춰요. XLSX를 처음 확인할 때는 통합 문서를 한 번만 해석해요.
- 편집을 저장한 뒤 아직 새로고침하지 않은 결과를 더 빨리 복사해요. 열을 옮기거나 숨기지 않았다면 내보낼 때도 편집하지 않은 행의 값을 복제하지 않아 메모리 할당이 줄고 더 빨라요.
- 편집을 저장한 뒤 새로고침하기 전에도 저장한 값을 열의 데이터 형식에 맞추고 [비교]에 반영해요. SQLite와 ClickHouse에서는 저장한 값의 형식을 바꾸지 않아요.

**고친 것**
- 읽기 전용 연결에서 쓰기 문장을 조회로 잘못 판별할 수 있던 경우를 막았어요. PostgreSQL의 유니코드 식별자, MariaDB의 실행 주석, Oracle과 SQL Server의 `EXPLAIN`을 더 엄격하게 판별해요.
- MySQL에서 CA 인증서 파일을 지정하면 [CA 검증] (`verify-ca`)과 `verify-full` 모두 지정한 CA만 신뢰해요. 로컬 MySQL에 연결할 때 서버가 알려 준 유닉스 소켓으로 옮겨 가지 않고 TCP 연결을 유지해요.
- 앱에 포함된 SQLite를 `3.55.0`으로 올리고 방어 모드(`DEFENSIVE`)를 켰어요. 지나치게 깊게 중첩된 JSON이나 SQLite 뷰를 읽다가 앱이 종료될 수 있던 문제도 고쳤어요.
- SQL Server에서 열의 기본값을 바꾸거나 없앨 때 기존 제약 이름에 특수 문자가 있어도 올바르게 인용해요. SQL*Plus와 sqlcmd용 덤프도 이름과 글을 각 CLI에 맞게 인용하고, SQL*Plus용은 긴 글을 여러 줄로 나눠 써요.
- 결과 편집의 [SQL 복사]가 값을 DB에 맞는 리터럴로 쓰고, 이름이나 문자열 안의 `?`, `$1` 같은 글자를 바인드 자리로 잘못 바꾸지 않아요.
- 가져올 파일을 읽을 때 쓰는 메모리에 상한을 뒀어요. XLSX는 시트를 뺀 항목의 압축을 푼 크기를 합쳐 512 MiB까지, CSV는 레코드 하나에 64 MiB까지 읽어요.
- 운영 환경이거나 환경을 확인할 수 없으면 인메모리 화면의 검색어와 핫 키, 메모리 분석에서 키 이름을 가려요. 이름에 `pwd`, `credential`, `private_key` 등이 든 키도 비밀로 보고 가려요.
- 쿼리 이력과 오류 알림에서 비밀번호 등 자격 증명을 가리는 범위를 넓혔어요. 업데이트는 공식 배포 저장소에만 요청하고, 설치 직전에 서명을 확인한 파일과 같은지 다시 확인해요.

**알아 둘 점**
- MySQL에서 `verify-ca`를 쓰려면 CA 인증서 파일을 지정해야 해요. 기본 공개 루트로 검증하려면 `verify-full`을 고르고 CA 파일 칸을 비워 주세요. `verify-full`에서도 CA 파일을 지정하면 그 파일의 CA만 신뢰해요.
- 로컬 MySQL에는 TCP(`127.0.0.1`)로 연결하며 유닉스 소켓으로 자동 전환하지 않아요. 소켓 연결만 허용하는 서버라면 TCP 연결을 켜 주세요.
- SQLite `3.55.0`과 방어 모드를 적용하면서 식의 깊이가 1,000을 넘는 뷰가 든 SQLite 파일은 열리지 않아요. 파일 내용은 바꾸지 않아요.
- SQL*Plus나 sqlcmd용으로 내보낼 때 이름에 제어 문자가 있거나 정의를 CLI에서 안전하게 실행할 수 없는 표는 건너뛰어요. 대상을 [Tessera 편집기]로 바꾸면 이런 표도 내보낼 수 있어요.
- 시트를 뺀 항목의 압축을 푼 크기가 합쳐서 512 MiB를 넘는 XLSX는 열리지 않아요. CSV는 64 MiB를 넘는 레코드가 있으면 그 자리에서 읽기를 멈추고 행 번호를 알려 줘요.
- MySQL 연결 직후 실행 SQL의 문자열 안에 백슬래시(`\`)가 있으면 저장과 연결을 거부해요. 서버 설정에 따라 여러 문장으로 읽힐 수 있는 SQL은 실행 계획을 요청하지 않아요.

</details>

[업데이트 노트](CHANGELOG.md)

## 설치와 업데이트

Tessera는 공식 배포 저장소에서 새 버전을 확인해요. 업데이트를 선택하면 파일을 내려받고 서명을 검증해요. 검증이 끝나면 **[다시 시작하여 적용]**을 누르세요. 이 서명은 운영체제의 게시자 인증과 별개라 처음 설치할 때 경고가 나타날 수 있어요. 위의 공식 링크에서 받은 파일인지 먼저 확인하세요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.20.1.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 앱을 열 때 Gatekeeper가 개발자를 확인할 수 없다고 알리면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안**에서 **그래도 열기**를 누르고 **열기**를 선택해요.

</details>

<details>
<summary><b>Windows</b>에서 설치할 때</summary>

1. Edge에서 다운로드 경고가 뜨면 **⋯ › 유지 › 그래도 계속**을 선택해요.
2. `Tessera-Windows-setup-0.20.1.exe`를 실행해요. 관리자 권한은 필요 없어요.
3. SmartScreen의 PC 보호 안내가 뜨면 **추가 정보 › 실행**을 선택해요.
4. 폐쇄망에서는 `Tessera-Windows-offline-setup-0.20.1.exe`를 옮겨서 설치해요. 업데이트할 때도 새 버전의 폐쇄망용 설치 파일을 실행하세요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 내장 · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · 영어</td></tr>
</table>
