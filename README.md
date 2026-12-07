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
  최신 버전 <b>0.9.15</b> · 2026-12-07 출시 · <a href="CHANGELOG.md">업데이트 노트</a>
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

## 이번 판에서 바뀐 점 (0.9.15)

각 줄 끝 〔 〕는 어디서 무엇으로 확인했는지입니다. '단위 시험'은 개발 맥에서 앱 코드 시험으로, '공용 PC'는 시험용 Windows PC에서 소프트웨어 그리기(GPU 끔)를 강제해 잰 것입니다.

### 고친 점
- **Windows: 원격·가상 데스크톱(VDI)에서 글자를 칠 때 버벅임을 줄이려고, 소프트웨어 그리기 장치(Microsoft Basic Render Driver 등)·VMware 가상 그래픽 장치·Horizon 원격 접속을 알아보면 가벼운 그리기와 부분 그리기를 켭니다.** 그래픽 카드(GPU)를 쓰는 보통 PC는 그대로입니다. 〔단위 시험(장치 표본: Basic Render·VMware SVGA·VirtualBox는 켬, NVIDIA·AMD·Intel 그래픽은 그대로) · 공용 PC에서 켜짐 확인 · Horizon 접속 판정은 실제 Horizon에서 확인 안 함〕
  - 가벼운 그리기에서는 커서 깜박임을 끕니다. 가만히 둘 때 화면을 다시 그리지 않게 하려는 것입니다. 공용 PC에서 가만히 60초 둘 때 다시 그리기가 초당 2회 → 0회, 앱 CPU 2.5% → 0.8%가 됐습니다. 〔공용 PC〕
  - 이 판이 실제 VDI(Horizon)에서 버벅임을 줄였는지는 아직 확인하지 않았습니다. 〔확인 안 함〕
- **설정 › 진단 › '화면 그리기 방식'에서 자동(권장)·가벼운 그리기·기본을 고를 수 있습니다.** 자동은 위의 장치·접속일 때 가벼운 그리기를 씁니다. 〔단위 시험(저장·다시 시작 뒤 반영)〕
- **설정 › 편집기 › '입력할 때 자동 제안'을 끌 수 있습니다(기본 켬).** 끄면 글자를 칠 때 표·컬럼 제안을 계산하지도 띄우지도 않고, 직접 열기는 그대로 됩니다. 공용 PC에서 끄니 빈 탭에 100타 칠 때 앱 CPU가 23.1% → 12.7%였습니다. 〔단위 시험 · 공용 PC〕
- **제안 목록 직접 열기: 맥 ⌘I, Windows Ctrl+I(두 플랫폼 보조 키 Ctrl+Space).** 예전에는 맥 메뉴 표기가 ⌘I였지만 실제로 묶여 있지 않았습니다. 한글 조합 중에도 열립니다. 〔단위 시험(실제 키 묶음) · 공용 PC에서 Ctrl+I로 목록 열림 확인〕
- **탭 옮기기·바꾸기 키를 맥과 Windows에 맞췄습니다.** Windows 탭 옮기기는 Ctrl+Alt+←/→(Ctrl+Shift+PgUp/PgDn도 그대로), 바꾸기는 Ctrl+Alt+F(Ctrl+H도 그대로)입니다. 〔단위 시험(표기 = 실제 묶음)〕

### 알아 둘 점
- **VDI에서 여전히 버벅이면:** 설정 › 진단 › '화면 그리기 방식'을 '가벼운 그리기'로 바꿔 보시고, 1~2분 글자를 친 뒤 [파일] › [진단 로그 내보내기…]로 만든 zip을 보내 주세요. 진단 줄에 화면 장치·원격 접속·그리기 방식이 남아 원인을 가르는 데 씁니다.
- 가벼운 그리기에서는 커서가 깜박이지 않습니다.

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
