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
  최신 버전 <b>0.14.0</b> · 2026-12-17 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.14.0/Tessera-macOS-0.14.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.14.0/Tessera-Windows-setup-0.14.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.14.0/Tessera-Windows-offline-setup-0.14.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.14.0

PostgreSQL 연결 하나로 여러 데이터베이스를 오가며 작업할 수 있어요. 결과 표에서는 여러 행을 함께 고르고 값 끝에 숨은 공백도 확인할 수 있어요. Switch between databases on a single PostgreSQL connection. In the results grid, you can select multiple rows and spot trailing spaces.

**새로 생긴 것**
- PostgreSQL 연결을 펼치면 같은 서버에 있는 여러 데이터베이스가 보여요. 연결 → 데이터베이스 → 스키마 → 객체 순서로 펼쳐 보거나 작업할 데이터베이스를 바꿀 수 있어요. 외부 테이블과 분할 인덱스도 목록과 검색 결과에 나타나요.
- Expand a PostgreSQL connection to see the databases on that server. Browse from connection to database to schema to object, or switch to another database. Foreign tables and partitioned indexes now appear in the list and search results.
- 도구 모음과 상태 줄, 탭에서 현재 데이터베이스를 확인할 수 있어요. 다른 데이터베이스로 바꿔도 이전에 열어 둔 결과 표의 변경 사항이 새 데이터베이스에 잘못 저장되지 않도록 막아 줘요.
- Check the current database in the toolbar, status bar or tab. When you switch databases, Tessera prevents edits in an earlier results grid from being saved to the wrong database.

**좋아진 것**
- 결과 표에서 [행 추가]를 누르면 새 행으로 이동해 첫 칸부터 바로 입력할 수 있어요. 행 번호를 클릭해 한 행을 고르거나, Ctrl(맥에서는 Cmd)을 누른 채 클릭해 떨어진 행을 하나씩 더 고르세요. Shift를 누르면 연속된 행을 선택해요. 선택한 행을 한꺼번에 복사하거나 복제하거나 삭제할 수 있어요. SQL 편집기에서도 줄 번호를 끌어 여러 줄을 선택할 수 있어요.
- Choose [Add row] in the results grid to start typing in the first cell of the new row. Click a row number to select it, Ctrl-click (Cmd-click on Mac) to add nonadjacent rows, or Shift-click to select a range. You can copy, duplicate or delete the selected rows together. In the SQL editor, drag across line numbers to select multiple lines.
- 값 앞뒤의 공백은 가운뎃점(·)으로 보여요. 예를 들어 `'text       '`처럼 끝에 공백이 일곱 개 있으면 셀 오른쪽에도 공백 표시가 나타나요. 좁은 셀을 편집할 때는 넓은 한 줄 입력창이 셀 위에 떠서 첫 글자부터 볼 수 있어요. 편집하거나 필터를 적용하고 복사하거나 저장해도 뒤쪽 공백은 그대로 남아요.
- Middle dots (·) mark leading and trailing spaces. A badge on the right also flags trailing spaces, like the seven in `'text       '`. When you edit a narrow cell, a wider single-line field opens over it so you can see the start of the value. Editing, filtering, copying and saving preserve trailing spaces.
- Windows PC 한 대에서 소프트웨어 렌더링(WARP)으로 0.13.0과 이번 버전을 다섯 번씩 번갈아 비교했어요. 10만 행 조회를 마친 뒤 결과 표를 처음 보여 줄 때 전체 화면을 다시 그린 횟수가 200회 중 200회에서 200회 중 0회로 줄었어요. 처음 갱신한 화면 면적은 평균 53% 줄었어요.
- We alternated between 0.13.0 and this version in five paired tests on one Windows PC using software rendering (WARP). When the grid first appeared after a 100,000-row query, full-screen redraws dropped from 200 out of 200 to 0 out of 200. The first update covered 53% less screen area on average.
- 다섯 쌍의 측정에서 평균 CPU 사용량이 얼마나 줄었는지 중앙값으로 비교했어요. 결과 표와 연결 목록에서 마우스 포인터를 행 사이로 옮길 때 각각 34%와 40%, 객체 트리를 60Hz로 스크롤할 때 26%, 10만 행을 조회할 때 25%, 설정 창을 열고 닫을 때 19% 줄었어요.
- Across the five pairs, the median reduction in average CPU use was 34% when moving the pointer between grid rows, 40% when moving between connections, 26% when scrolling the object tree at 60 Hz, 25% when querying 100,000 rows and 19% when opening and closing Settings.

**고친 것** — 결과 표에서 아무 값도 입력하지 않은 새 행이 뜻하지 않게 저장되거나 행 번호를 다시 클릭하면 편집이 막히던 문제를 고쳤어요. Tessera no longer saves untouched blank rows by mistake or blocks editing when you click a row number again. PostgreSQL에서 일반 테이블로 데이터를 가져올 때 스키마 이름을 생략해도 올바른 테이블을 찾으면 가져오기를 계속해요. PostgreSQL imports now proceed when you omit the schema name and PostgreSQL resolves the name to a regular table.

**알아 둘 점**
- 한 연결에서 여러 데이터베이스를 트리로 탐색하는 기능은 PostgreSQL부터 지원해요. SQL Server 등 다른 데이터베이스는 기존 연결 방식을 그대로 사용해요.
- PostgreSQL is the first to support browsing multiple databases in one connection tree. SQL Server and other databases still use their existing connection methods.
- 원격 가상 데스크톱(VDI)에서는 네트워크와 화면 전송 방식에 따라 체감 속도가 달라질 수 있어요. 큰 결과 표를 빠르게 스크롤할 때의 CPU 사용량은 다음 버전에서 더 줄여 나갈게요.
- On a remote virtual desktop (VDI), performance depends on your network and how the desktop streams the screen. In the next version, we’ll work on reducing CPU use further when scrolling quickly through large results.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.14.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.14.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
