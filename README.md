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
  최신 버전 <b>0.9.14</b> · 2026-12-07 출시 · <a href="CHANGELOG.md">업데이트 노트</a>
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

## 이번 판에서 바뀐 점 (0.9.14)

각 줄 끝 〔 〕는 어디서 무엇으로 확인했는지입니다. '단위 시험'은 개발 맥에서 앱 코드 시험으로 확인했다는 뜻입니다.

### 고친 점
- **화면을 그릴 때마다 연결 목록 파일을 디스크에서 읽던 것을 없앴습니다.** Windows 가상 데스크톱(VDI)에서 글자를 칠 때 버벅인다는 보고를 따라 찾은 곳입니다.
  - 탭 20개를 연 채 화면을 30번 그리는 시험에서 이 파일 읽기가 2,520번에서 0번이 됐습니다. 〔단위 시험〕
  - 이 고침으로 VDI에서 버벅임이 줄었는지는 확인하지 않았습니다. 〔확인 안 함〕
  - 다른 곳에서 연결 목록 파일이 바뀌면 2초마다 하는 확인, 창으로 돌아올 때, 연결하기 직전에 내용을 비교해 반영합니다. 연결하는 사이에 그 연결의 접속 설정(주소·포트·사용자 등)이 바뀌면 연결하지 않고 다시 연결하라고 알립니다. 다른 연결을 저장하는 것은 막지 않습니다. 〔단위 시험〕
- **탭을 닫아도 메모리가 남던 문제를 고쳤습니다.** 닫은 탭 편집기의 자동 완성 목록이 메모리에서 풀리지 않았습니다.
  - 결과 탭(SQL 실행 → 결과)을 200번 열고 닫을 때 탭마다 약 430KB씩 늘던 메모리가, 고친 뒤에는 20번째부터 200번째까지 늘지 않았습니다(탭당 −6.2KB). 처음 20번을 여는 동안 느는 몫(탭당 약 450KB)은 아직 나누어 보지 않았습니다. 〔Windows 시험 PC(GPU 있음) · 메모리 진단 빌드 · 화면 자동화 없이 키 입력으로 · 맥은 재지 않음〕
  - 오래 켜 두면 끝없이 쌓일 수 있던 내부 기억(자동 완성 실패 기록·외래 키·ROWID 판별 결과)을 각각 256개까지만 두고, 오래된 것은 버립니다. 〔단위 시험〕
- **CSV 가져오기(CP949): 읽지 못한 글자가 있으면 알립니다.** 미리보기에 그 수와 처음 나온 행을, 끝 요약에 그 수를 보여 줍니다(예전에는 알리지 않고 �로 바꿨습니다). 앞에 다른 경고가 아주 많으면(1,000개) 미리보기의 행 번호가 '?'로 보일 수 있습니다. 거부 행 파일에는 그 글자를 `&#65533;` 대신 `?`로 씁니다. 〔단위 시험〕
- **결과 변경 검토 창: 연결이 끊기면 그 사실과 보내지 않은 편집이 몇 건 남았는지 알립니다.** 끊긴 채 커밋하면 '롤백되었습니다'만 말하던 것을, 저장하지 못했고 편집은 그대로 남아 있다고 알립니다. 〔단위 시험〕
- **결과 표의 행 번호 칸에서 F2·Enter를 누르면 그 행의 첫 칸을 고칩니다.** 예전에는 아무 반응이 없었습니다. 〔단위 시험〕
- **실행 중에 실행계획을 누르면 '실행 중에는 쓸 수 없습니다'라고 알립니다.** 예전에는 말없이 버렸습니다. 〔단위 시험〕
- **실행 기록: 행 수를 알려 주지 않는 문장(DDL, SQL Server NOCOUNT)은 '0행' 대신 '행 수 보고 없음'으로 보입니다.** 〔단위 시험〕
- **진단 로그 묶음: 홈 폴더 경로를 가립니다.** 0.9.13에서는 두 번째 내보내기부터 묶음 안 기록에 내려받기 폴더의 전체 경로(계정 이름 포함)가 들어갈 수 있었습니다. 이제 내보낸 묶음은 파일 이름만 기록하고, 기록에 적힌 지금 홈 폴더 경로는 기록할 때와 묶을 때 `~`로 바꿉니다. 홈 폴더 경로와 글자가 똑같지 않은 경로(대소문자·구분자 표기가 다른 것)나 경로 밖에 적힌 계정 이름은 가리지 않습니다. 〔단위 시험(개발 맥) · Windows 실제 내보내기는 확인 안 함〕
- **엑셀(xlsx·xlsm) 가져오기 부품을 보안 판으로 올렸습니다.** 동작·화면은 바뀌지 않습니다. 〔단위 시험(xlsx·xlsm 가져오기)〕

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
