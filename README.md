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
  최신 버전 <b>0.11.0</b> · 2026-12-13 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.11.0/Tessera-macOS-0.11.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.11.0/Tessera-Windows-setup-0.11.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.11.0/Tessera-Windows-offline-setup-0.11.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.11.0

여러 테이블의 DDL과 데이터를 한 번에 내보내고, 단일 테이블 내보내기와 대용량 조회·편집기 성능까지 함께 다듬었어요.

**새로 생긴 것**
- 사이드바에서 첫 테이블을 고른 뒤 Shift를 누르고 마지막 테이블을 클릭하면 그 사이의 테이블이 모두 선택돼요. 따로 떨어진 테이블은 Mac에서 Cmd, Windows에서 Ctrl을 누르고 클릭해 하나씩 고를 수 있어요.
- 예를 들어 테이블 4개를 선택하고 마우스 오른쪽 단추를 눌러 보세요. 테이블을 만드는 SQL만 필요하면 [선택한 테이블 4개의 DDL 내보내기…]를, 데이터도 필요하면 [선택한 테이블 4개의 DDL과 데이터 통합 내보내기…]를 고르세요. PostgreSQL, MySQL, Oracle, SQL Server에서 외래 키 관계를 살펴 부모 테이블을 먼저 만들도록 순서를 정해요.
- [단일 SQL 파일]을 고르면 한 파일에 모아 저장해요. [폴더에 테이블별 파일 저장]을 고르면 데이터는 CSV, TSV, JSON, SQL (INSERT 문), XLSX (Excel) 형식으로 나눠 저장할 수 있어요.
- 테이블 하나를 마우스 오른쪽 단추로 클릭하고 [데이터 내보내기…]를 고르면 필요한 열과 행만 골라 저장할 수 있어요. WHERE 조건식, 정렬 기준 (ORDER BY), 최대 행 수 (LIMIT)를 정하고 형식과 인코딩을 바꿔 보세요. CSV 등은 디스크에 파일을 쓰지 않고도 처음 10행까지 미리 볼 수 있어요.
- 데이터나 DDL을 내보낼 때는 임시 파일에 다 쓴 뒤에만 기존 파일을 교체해요. 도중에 취소하거나 연결이 끊겨도 기존 파일이 남아요. 다시 쓸 수 없는 작업용 보조 세션은 폐기하고 기본 조회 연결은 그대로 유지해요.
- GitHub 업데이트 노트와 소개 페이지의 안내 그림이 밝은 테마와 어두운 테마에 맞춰 바뀌어요. 테마를 구분할 수 없는 환경에서는 이번 업데이트 노트의 두 그림이 어두운 테마로 보여요.

| 무엇이 | 0.10.0 | 0.11.0 |
|:--|--:|--:|
| Oracle 10만 행 CSV 내보내기 | 49.8~53.8초 | **27.2~30.0초** |
| PostgreSQL 1만 열 메타데이터 조회 | 2.46초 | **0.20초** |
| Windows VDI(WARP) 200KB SQL 입력 CPU | 24.9% | **23.3%** |
| Windows VDI(WARP) 40줄 SQL 입력 CPU | 25.1% | **22.6%** |

**좋아진 것**
- Oracle은 11g와 19c에서 측정했어요. Windows 가상 데스크톱(VDI)의 CPU 사용량은 소프트웨어 그리기(WARP)를 켜고 화면 배율 100%에서 6번씩 측정한 중앙값이에요.
- 20만 행에 이르는 대용량 조회 결과를 여러 행씩 묶어 처리해요. 결과 표에 긴 글(CLOB)을 표시하거나 복사할 때 메모리를 덜 쓰고, 자동완성 후보를 찾거나 사이드바의 테이블 목록을 그릴 때 중복 작업을 줄였어요.
- 결과가 보관 상한을 넘으면 다시 실행해도 안전한 조회에서 [전체 행 스트리밍 내보내기…]로 모든 행을 파일에 바로 쓸 수 있어요. 원래 SQL을 서버에서 다시 실행하므로 결과 표에서 적용한 필터와 정렬은 반영되지 않아요.
- 스키마의 DDL을 읽기 쉽게 정리하고, 저장이 끝날 때까지 기존 파일을 보호해요.

**고친 것** — PostgreSQL에서 파티션이나 상속 관계가 있는 테이블의 행이 중복되지 않도록 고쳤어요. 복원할 때 시퀀스의 다음 번호와 생성 열도 올바르게 처리해요. MySQL에서 시간대가 `+09:00`인 연결로 내보낸 `TIMESTAMP` 값이 복원 후에도 같은 시각을 가리켜요. 자동 증가 키의 `0` 값과 숨은 열의 데이터도 보존해요. Oracle 11g에서는 가상 열을, 19c에서는 `INVISIBLE` 열을 올바르게 복원해요. `US7ASCII` 서버에 `CP949`로 연결해 내보낸 한글은 복원 후에도 원래 바이트를 유지해요. SQL Server에서 `IDENTITY` 값을 유지하고 계산 열과 `ROWVERSION`은 서버에서 다시 만들도록 했어요. 외부 도구용 스크립트에서는 `GO`로 실행할 묶음을 나눠요. 원격 Oracle 19c에서 연달아 내보낼 때 `DBMS_METADATA` 설정을 바꾸거나 되돌리는 응답이 잠시 늦어지면 작업이 중단되던 문제를 고쳤어요. 소수점 뒤에 키워드가 오거나 점(`.`) 뒤에 공백이나 주석이 있어도 SQL 문장을 올바르게 나눠요. 중첩 블록과 트랜잭션의 경계, PostgreSQL의 달러 인용 구문도 더 정확하게 구분해요. 커밋 도중 연결이 끊겨 결과를 알 수 없을 때 같은 변경을 다시 커밋하지 않도록 보호해요. 이미 종료된 세션은 연결 풀에서 다시 빌려주지 않아요.

**알아 둘 점**
- 여러 테이블을 단일 SQL 파일로 내보내거나 폴더에 테이블별 SQL INSERT 파일로 저장할 때는 복원 호환성을 위해 UTF-8 인코딩을 사용해요.
- Oracle 11g에서 별도 시퀀스와 트리거로 번호를 매긴다면 이 두 객체의 DDL도 따로 내보내 주세요.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.11.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.11.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
