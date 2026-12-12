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
  최신 버전 <b>0.9.17</b> · 2026-12-12 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.9.17/Tessera-macOS-0.9.17.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.9.17/Tessera-Windows-setup-0.9.17.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.9.17/Tessera-Windows-offline-setup-0.9.17.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.9.17

조회 결과가 많아도 첫 화면을 먼저 볼 수 있고, 결과 표에서 검색하거나 데이터를 내보낼 때 기다리는 시간이 줄었어요.

**새로 생긴 것**
- 조회가 끝날 때까지 기다리지 않아도 먼저 받은 행부터 보여 드려요. 결과는 기본 20만 행까지 보관해요. 더 필요하면 다시 실행해도 안전한 조회에서 [처음부터 다시 실행해 모두 받기]를 한 번 눌러 전체를 받을 수 있어요. 설정 › 편집기·실행 › 결과에서 화면에 표시할 행 수와 보관할 행 수를 따로 정할 수 있어요.
- 결과 표에서 바로 고칠 수 있는 항목을 더 정확하게 가려내요. 집계나 조인 결과, 계산식으로 만든 값처럼 직접 바꾸면 안 되는 항목은 미리 편집을 막아요.
- 설정 › 진단이나 정보 창의 업데이트 칸에서 [자세히 보기]를 누르거나, 정보 창에서 [웹에서 그림과 함께 보기]를 누르면 브라우저에서 해당 버전의 GitHub 업데이트 노트가 열려요. 폐쇄망이나 오프라인에서도 앱 안의 글을 읽을 수 있고, 앱이 그림을 받으려고 외부에 접속하지 않아요.

| 무엇이 | 0.9.16 | 0.9.17 |
|:--|--:|--:|
| Oracle 10만 행 조회 | 11.6초 | **5.3초** |
| 대용량 조회 후 다음 질의(PostgreSQL) | 1.5초 | **즉시** |

**좋아진 것**
- 10만 행이 담긴 결과 표에서 검색은 약 3배, INSERT 문으로 내보내기는 약 5배 빨라졌어요.
- 긴 SQL을 입력할 때 글자가 더 부드럽게 따라와요.
- Windows 원격·가상 데스크톱에서 글자를 입력할 때 앱의 CPU 사용량이 약 38% 줄었어요.
- 글자와 배경의 대비를 높이고 화면 배율에 맞춰 간격을 다듬어 표와 안내 문구를 읽기 편해졌어요.

**고친 것** — Oracle 자동 연결에 실패하면 실제로 사용할 수 있는 설치 방법과 설정 위치를 안내하도록 바로잡았어요. 결과 표를 열어 둔 채 글자 배율을 바꿀 때 행 번호 칸의 너비도 함께 바뀌도록 고쳤어요. 찾은 글자를 둘러싼 테두리가 첫 글자의 획에 닿던 문제와 앱 안의 업데이트 노트에서 이전 버전의 소제목 일부가 빠지던 문제를 고쳤어요. 대용량 조회를 멈추거나 결과를 일부만 받았을 때 상태줄과 복사·내보내기 안내에 받은 행 수와 결과가 잘렸는지를 일관되게 표시해요.

**알아 둘 점**
- 결과가 보관 상한(기본 20만 행)을 넘으면 화면에 안내가 나와요. 설정 › 편집기·실행 › 결과에서 [메모리에 둘 최대 행]을 바꾸거나, 제한 없이 모두 받으려면 `0`으로 설정하세요.
- Windows 원격·가상 데스크톱에서 CPU 사용량을 더 줄이는 작업은 다음 버전에서도 이어 갈게요.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.9.17.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.9.17.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
