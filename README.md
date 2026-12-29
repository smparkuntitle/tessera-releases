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
  최신 버전 <b>v0.23.0</b> · 2026-12-30 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.23.0/Tessera-macOS-0.23.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 탑재 Mac용</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.23.0/Tessera-Windows-setup-0.23.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.23.0/Tessera-Windows-offline-setup-0.23.0.exe">폐쇄망용 설치 파일 내려받기</a></sub>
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

## 이번 버전 v0.23.0

좁은 창과 130% 확대 화면의 레이아웃, 대비, 키보드 조작을 다듬었어요. 큰 바이너리(`BLOB`) 표시와 16진 뷰어, Redis·Valkey 바이너리 편집 준비도 빨라졌어요.

<details>
<summary>변경 사항 펼쳐 보기</summary>

**좋아진 것**
- 좁은 창이나 130% 확대 화면에서도 영어 사이드바의 [새 폴더]·[연결 추가]가 보이고 `Tab`·`Enter`·`Space`로 정렬 메뉴와 단추를 조작할 수 있어요. 결과 패널 도구줄은 두 줄로 정리해 기본 배치에서 편집·필터·연결 끊김에도 첫 행이 보이고, 결과 비교는 좁은 창에서 옵션을 접어 표를 먼저 보여 줘요.
- 셀 편집, 변경 검토, 16진 뷰어 창은 제목과 하단 동작 단추를 고정한 채 본문만 스크롤해요. 확대된 객체 검색의 안내·단추 겹침, 스키마 비교·ERD 단추 잘림, 내보내기 구분자·ISO 옵션 가림, 표 구조의 빈 주석 안내와 기본값 예시를 함께 고쳤어요.
- 새로 계산한 열 폭에서는 확대된 결과 표의 기본 키와 필터 열 이름을 자료형보다 먼저 보여 주고, 비활성 [비교] 단추의 글자와 테두리 대비를 높였어요. 다중 선택은 바깥 둘레와 활성 셀·우클릭 대상을 선 두께로 구분하고, 위험·트랜잭션 확인 창은 [취소]에 초기 초점 테두리를 표시해요.
- 큰 바이너리(`BLOB`) 셀을 결과 표에 처음 표시할 때 500자 미리보기에 필요한 앞부분만 읽어요. Apple M1 Pro 합성 시험에서 1 MiB 첫 표시가 35.0 ms에서 0.25 ms로 약 99%, 64 KiB 새 행 스크롤이 49.3 ms에서 1.54 ms로 약 97% 줄었어요. [복사]와 검색은 원본 전체를 써요.
- 셀 뷰어의 16진 덤프를 한 버퍼에 쓰고 일반 ASCII 줄 너비 계산을 줄였어요. Apple M1 Pro 합성 시험에서 64 KiB 16진 처음 열기 시간이 3.35 ms에서 0.38 ms로 약 89%, 같은 서식의 줄바꿈 재계산 시간도 약 81% 줄었어요.
- Redis·Valkey 키 편집기에서 바이너리를 16진 글로 바꿀 때 한 버퍼에 쓰고 검증된 UTF-8 글을 재사용해요. Apple M1 Pro 합성 시험에서 1 MiB 바이너리 편집 준비 시간이 33.3 ms에서 2.53 ms로 약 92%, 64 KiB UTF-8 편집 준비 시간이 약 19% 줄었어요.

**알아 둘 점**
- 큰 바이너리(`BLOB`) 결과에서 검색어를 켠 채 스크롤하면 일치 확인을 위해 원본 전체를 읽으므로 시간이 더 걸릴 수 있어요. 위 수치는 서버 응답과 화면 출력 완료 시간을 뺀 macOS 단일 연산 시험 결과예요.
- 위험·트랜잭션 확인 창에서 초기 초점이 [취소]에 놓이면서 `Enter`와 `Space`는 키를 뗄 때 취소돼요. `Esc`는 누를 때 바로 취소되며, 키보드로 실행하려면 `Tab`으로 동작 단추로 옮긴 뒤 누르세요.

</details>

[업데이트 노트](CHANGELOG.md)

## 설치와 업데이트

Tessera는 공식 배포 저장소에서 새 버전을 확인해요. 업데이트를 선택하면 파일을 내려받고 서명을 검증해요. 검증이 끝나면 [다시 시작하여 적용]을 누르세요. 이 서명은 운영체제의 게시자 인증과 별개라 처음 설치할 때 경고가 나타날 수 있어요. 위의 공식 링크에서 받은 파일인지 먼저 확인하세요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.23.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 앱을 열 때 Gatekeeper가 개발자를 확인할 수 없다고 알리면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안**에서 **그래도 열기**를 누르고 **열기**를 선택해요.

</details>

<details>
<summary><b>Windows</b>에서 설치할 때</summary>

1. Edge에서 다운로드 경고가 뜨면 **⋯ › 유지 › 그래도 계속**을 선택해요.
2. `Tessera-Windows-setup-0.23.0.exe`를 실행해요. 관리자 권한은 필요 없어요.
3. SmartScreen의 PC 보호 안내가 뜨면 **추가 정보 › 실행**을 선택해요.
4. 폐쇄망에서는 `Tessera-Windows-offline-setup-0.23.0.exe`를 옮겨서 설치해요. 업데이트할 때도 새 버전의 폐쇄망용 설치 파일을 실행하세요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 내장 · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · 영어</td></tr>
</table>
