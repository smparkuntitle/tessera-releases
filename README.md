<!-- 이 파일은 소스 저장소 release-notes/README.template.md에서 infra/release-publish.sh가 만든다. 여기서 직접 고치지 말 것 -->
<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Tessera 로고">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>모든 데이터를, 있는 그대로.</b><br>
  Oracle · PostgreSQL · MySQL/MariaDB · SQL Server를 한 앱에서 다루는 DB 클라이언트
</p>

<p align="center">
  최신 버전 <b>0.9.13</b> · 2026-12-06 출시 · <a href="CHANGELOG.md">업데이트 노트</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/latest/download/Tessera-macOS.dmg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg">
          <img src="assets/download-macos.svg" width="320" height="68" alt="macOS용 내려받기 (Apple Silicon)">
        </picture>
      </a>
      <br><sub>Intel Mac은 아직 지원하지 않습니다</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/latest/download/Tessera-Windows-setup.exe">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg">
          <img src="assets/download-windows.svg" width="320" height="68" alt="Windows용 내려받기">
        </picture>
      </a>
      <br><sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/latest/download/Tessera-Windows-offline-setup.exe">폐쇄망(인터넷 없는 PC)용 Windows 설치본</a></sub>
    </td>
  </tr>
</table>

## 처음 설치할 때

Tessera는 아직 Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 묻습니다.

**macOS**
1. 내려받은 `Tessera-macOS.dmg`를 열고 Tessera를 Applications 폴더로 끌어 놓습니다.
2. Tessera를 처음 열면 "확인할 수 없는 개발자" 안내가 뜹니다. **완료**를 누릅니다.
3. **시스템 설정 › 개인정보 보호 및 보안**의 맨 아래에서 Tessera 옆 **그래도 열기**를 누르고, 다시 묻는 창에서 **열기**를 누릅니다.

**Windows**
1. 내려받은 `Tessera-Windows-setup.exe`를 실행합니다.
2. "Windows의 PC 보호" 창이 뜨면 **추가 정보**를 누른 뒤 **실행**을 누릅니다.
3. 관리자 권한 없이 설치됩니다. 인터넷이 없는 PC에는 폐쇄망용 설치본을 쓰세요(필요한 구성 요소가 함께 들어 있습니다).

## 업데이트

새 판이 나오면 앱이 알아서 알려 주고, 누르면 받아서 설치한 뒤 다시 시작합니다. 폐쇄망에서는 새 설치본을 받아 덮어 설치하면 됩니다.

## 이전 판(0.8.20)으로 돌아가기

0.9 판(새 화면 — 0.9.0·0.9.1)에서 문제가 있으면 언제든 0.8.20으로 돌아갈 수 있습니다. 0.9 판은 연결·설정·편집기 파일을 0.8.20이 읽는 형식으로 저장하므로 그대로 보입니다(0.9 판에서 바꾼 연결·설정도 이어집니다). 비밀번호는 0.8.20 때 저장한 것이 그대로 남아 있고, 0.9 판에서 새로 저장하거나 바꾼 비밀번호는 0.8.20에서 다시 넣어야 합니다. 연결 목록의 폴더·접힘·패널 크기와 스니펫은 0.9.1의 것이라 0.8.20에서는 보이지 않습니다(지워지지 않습니다 — 0.9.1로 돌아오면 다시 보입니다). 0.9.0을 처음 실행하기 전 상태는 앱 데이터 폴더의 `backup-before-0.9.0` 사본에 있습니다.

1. Tessera를 닫습니다.
2. [0.8.20 릴리스](https://github.com/smparkuntitle/tessera-releases/releases/tag/v0.8.20)에서 설치본을 받습니다 — 맥 `Tessera-0.8.20-arm64.dmg` · Windows `Tessera_0.8.20_x64-setup.exe`(폐쇄망 `Tessera_0.8.20_x64-offline-setup.exe`).
3. 그 위에 설치합니다(맥은 Applications 폴더에 덮어 놓기, Windows는 설치 파일 실행).
4. Tessera를 열면 0.8.20으로 열립니다. 맥은 앱이 바뀌었으므로 저장된 비밀번호를 처음 읽을 때 키체인 암호 창이 다시 뜹니다 — 로그인 암호를 넣고 [항상 허용]. 새 판 업데이트 알림이 오면 '나중에'를 누르세요.

## 이번 판에서 바뀐 점 (0.9.13)

### 고친 점
- **Windows: GPU 없이 화면을 그리는 환경(가상 데스크톱·원격 데스크톱 등)에서 글자를 칠 때 버벅이던 것을 줄였습니다.**
  - 글자마다 창 전체를 다시 그리던 것을 바뀐 곳만 그리고 그곳만 화면에 알리게 바꿨습니다. GPU가 없거나 원격 세션일 때 저절로 켜집니다.
  - 시험 PC에서 GPU 없는 그리기로 잰 값: 키를 누르고 화면에 나오기까지 66ms → 34ms(중간값), 글자를 칠 때 앱 CPU 296% → 20%, 가만히 둘 때 72% → 2%.
  - 가만히 둘 때 화면을 다시 그리라는 요청이 초당 60번에서 4번으로 줄었습니다.
- **아주 긴 SQL(200KB) 끝에서 글자를 칠 때 화면이 멈추던 것을 고쳤습니다.** 예전에는 Windows에서 치는 동안 화면이 갱신되지 않았고, 맥에서도 글자 하나에 75ms가 걸렸습니다(지금 12ms).
- **글자를 칠 때 편집기 밖 화면(사이드바·탭 줄·결과)을 다시 그리지 않습니다.**
- **진단 로그에 화면 장치와 그리기 수치가 들어갑니다.** [파일] › [진단 로그 내보내기…]로 만든 묶음을 보내 주시면 원인을 가르는 데 씁니다. SQL·비밀번호·사용자 이름은 들어가지 않습니다.
- **자동 완성: Enter를 누르면 화면에 보이는 대로 됩니다.**
  - Enter로 넣을 줄만 진하게 칠합니다. Enter가 줄바꿈이 되는 상태면 테두리만 두르고 'Tab: 넣기 · Enter: 줄바꿈'을 보입니다. Tab은 언제나 넣습니다.
  - 대소문자만 다른 이름(`emp` → `EMP`)은 Enter로 넣습니다.
  - 한글 마지막 글자를 치고 바로 Enter를 누르거나, 빠르게 치다 목록이 바뀌기 전에 Enter를 누르면, 그때 보이던 대로 넣습니다(예전에는 줄바꿈).
  - 마우스를 올린 줄과 키로 고른 줄의 색을 나눴습니다. 메뉴 전부에 같게 적용했습니다.
- **다크 모드에서 고른 것이 잘 보이게 했습니다.** 자동 완성 목록 테두리, 사이드바에서 고른 개체, 결과 하위 탭, 초점 테두리, 글 선택 색을 더 또렷하게 했습니다.
- **PostgreSQL: 수동 커밋 탭에 커밋하지 않은 변경이 있으면 [중지] 전에 묻습니다.** PostgreSQL은 문장 하나가 취소되면 그 트랜잭션 전체를 더 쓸 수 없게 만들어, 남은 변경은 롤백만 할 수 있습니다(0.9.12에도 같았음).
- **Oracle(thin): 망이 급한 신호를 넘기지 않는 경우에도 [중지]가 연결을 끊지 않고 멈춥니다(19c에서 확인).** 11.2에서는 여전히 연결을 끊을 수 있어, 커밋하지 않은 변경이 있으면 먼저 묻습니다.
- **망이 잠깐 멈춘 사이 [중지]를 누르면 12초까지 기다리던 것을 줄였습니다.** 망이 돌아오면 바로 다시 멈추기를 보냅니다.
- **Ctrl+T(⌘T)를 빠르게 두 번 누르면 탭이 두 개 열립니다.** 예전에는 두 번째 누름을 버렸습니다.
- **세션을 되살린 뒤 새 탭 이름이 되살린 탭과 겹치던 것을 고쳤습니다.** 언어를 바꾼 뒤 되살려도 같습니다.
- **같은 일을 '중단'과 '중지'로 다르게 부르던 것을 '중지' 하나로 맞췄습니다.** [중지] 확인 창은 지금 연결의 종류만 적습니다.
- **Windows: 실행 파일에 판 정보가 들어갑니다.** 탐색기 속성 › 자세히에서 파일 버전·제품 버전이 보입니다.
- **Windows: 제거할 때 '설정과 저장된 비밀번호도 지우기'를 고를 수 있습니다.** 기본은 예전처럼 남깁니다(다시 설치하면 그대로 쓰입니다). 업데이트에는 이 칸이 나오지 않습니다.

지난 판들의 노트는 [CHANGELOG.md](CHANGELOG.md)에 있습니다.

## 주요 기능

- **한 앱, 네 가지 DB** — 별도 클라이언트 설치 없이 바로 연결합니다. Oracle 11g도 Instant Client 없이 붙습니다.
- **글자가 깨지지 않는 연결** — US7ASCII·CP949 같은 오래된 문자셋의 한글도 서버에 있는 그대로 읽고 씁니다.
- **빠른 SQL 편집기** — 자동 완성, 문장 단위 실행, 탭마다 따로 쓰는 DB 세션, 실행 계획.
- **큰 결과도 가볍게** — 수십만 행 결과를 부드럽게 넘겨 보고, 표 안에서 바로 고쳐 저장합니다.
- **가져오기·내보내기** — CSV·TSV·엑셀·JSON·INSERT 문. 엑셀에서 복사한 내용을 표에 바로 붙여 넣습니다.
- **옮겨 오기 쉬움** — DBeaver·SQL Developer·DataGrip의 연결 목록을 가져옵니다(비밀번호는 가져오지 않음).
- **클라우드 DB** — AWS·Azure·Google Cloud·Oracle Cloud의 DB에 맞는 인증·보안 연결을 고릅니다.
- **비밀번호는 안전하게** — 운영체제 키체인(맥)·자격 증명 관리자(Windows)에만 저장합니다.

## 지원 환경

- **DB** — Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server
- **운영체제** — macOS(Apple Silicon) · Windows 10·11(64비트)
- **화면 언어** — 한국어 · English
