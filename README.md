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
  최신 버전 <b>0.13.0</b> · 2026-12-15 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.13.0/Tessera-macOS-0.13.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.13.0/Tessera-Windows-setup-0.13.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.13.0/Tessera-Windows-offline-setup-0.13.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.13.0

테이블 관계도(ERD)에서 여러 테이블의 구조와 연결을 한눈에 볼 수 있어요. Windows 가상 데스크톱에서는 SQL 입력과 탭 전환이 더 빨라졌어요. Explore tables and their relationships in a new diagram view. Typing SQL and switching tabs are faster on Windows virtual desktops.

**새로 생긴 것**
- Oracle, PostgreSQL, MySQL, SQL Server에서 테이블을 오른쪽 클릭하고 [관계도(ERD) 보기]를 선택하세요. 여러 테이블을 함께 선택하거나 스키마 전체의 관계도를 열 수도 있어요. 테이블이 많은 스키마에서는 연결이 많은 테이블부터 보여 줘요.
- In Oracle, PostgreSQL, MySQL and SQL Server, right-click a table and choose [View ERD]. You can also open a diagram for several selected tables or an entire schema. In large schemas, the most connected tables appear first.
- 주문이 어느 고객의 것인지 궁금하다면 주문 테이블에서 외래 키(FK)로 바로 연결된 테이블을 한 단계 펼쳐 보세요. 관계선을 선택하면 양쪽 열과 삭제 규칙이 아래에 나타나요. 이렇게 테이블 사이의 연결을 하나씩 따라갈 수 있어요.
- To see which customer placed an order, expand the orders table to show its immediate neighbors linked by foreign keys. Select a line to see the matching columns and the delete rule below the diagram. Follow the links one at a time to trace a path between tables.
- 필요한 테이블을 선택하고 [통합 DDL 추출]을 누르면 테이블 정의를 한 번에 내보낼 수 있어요. [Mermaid 복사]를 누르면 현재 관계도를 문서에 붙여 넣을 수 있는 코드로 복사해요.
- Select the tables you need and choose [Export combined DDL] to export their definitions together. Choose [Copy Mermaid] to paste the current diagram into a document as Mermaid code.

**좋아진 것**
- Windows 가상 데스크톱에서 소프트웨어 렌더링(WARP)을 쓸 때 SQL 입력, 사이드바 클릭, 탭 전환, 설정 창 열기와 닫기에 더 빠르게 반응해요. 예를 들어 사이드바에서 연결을 클릭한 뒤 앱이 처음 응답하기까지 걸린 시간의 중앙값이 25.0ms에서 15.3ms로 줄었어요.
- On Windows virtual desktops using software rendering (WARP), Tessera responds faster when you type SQL, click the sidebar, switch tabs or open and close Settings. For example, the median time to the first app response after selecting a connection fell from 25.0 ms to 15.3 ms.
- Windows PC 한 대에서 0.12.1과 다섯 번씩 번갈아 비교했어요. 평균 CPU 사용량은 편집 중인 SQL에 글자를 입력할 때 56%, 사이드바 그룹을 펼치고 접을 때 40%, 설정 창을 열고 닫을 때 88% 줄었어요. 60Hz 화면에서 편집기와 결과 표를 스크롤할 때도 화면이 더 고르게 움직여요.
- In five paired tests against 0.12.1 on one Windows PC, average CPU use fell by 56% when typing in an already modified query, 40% when expanding and collapsing sidebar groups and 88% when opening and closing Settings. Scrolling in the editor and results grid is also smoother on a 60 Hz display.

**고친 것** — 사이드바의 객체 목록 오른쪽에 스크롤바 자리를 따로 마련했어요. 이제 목록이 길어도 스크롤바가 개수나 예상 행 수를 가리지 않아요. The sidebar now reserves space for the scrollbar so object counts and estimated row counts stay visible even in long lists. SQL에 숫자를 입력할 때 관련 없는 자동 완성 목록이 뜨지 않아요. 설정 창을 닫고 편집기로 돌아오면 입력 커서가 바로 보여요. Typing numbers in SQL no longer brings up unrelated suggestions. The text cursor reappears as soon as you close Settings and return to the editor.

**알아 둘 점**
- 원격 가상 데스크톱(VDI)에서는 네트워크와 화면 전송 방식에 따라 체감 속도가 달라질 수 있어요. 큰 결과 표를 빠르게 스크롤할 때의 CPU 사용량은 다음 버전에서 더 줄여 나갈게요.
- On a remote virtual desktop (VDI), how fast the app feels depends on your network and how the desktop streams the screen. We’ll continue reducing CPU use when scrolling quickly through large results in future versions.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.13.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.13.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
