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
  최신 버전 <b>0.9.16</b> · 2026-12-11 출시 · <a href="CHANGELOG.md">업데이트 노트</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.9.16/Tessera-macOS-0.9.16.dmg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg">
          <img src="assets/download-macos.svg" width="320" height="68" alt="macOS용 내려받기 (Apple Silicon)">
        </picture>
      </a>
      <br><sub>Intel Mac은 아직 지원하지 않습니다</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.9.16/Tessera-Windows-setup-0.9.16.exe">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg">
          <img src="assets/download-windows.svg" width="320" height="68" alt="Windows용 내려받기">
        </picture>
      </a>
      <br><sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.9.16/Tessera-Windows-offline-setup-0.9.16.exe">폐쇄망(인터넷 없는 PC)용 Windows 설치본</a></sub>
    </td>
  </tr>
</table>

## 처음 설치할 때

Tessera는 아직 Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 묻습니다.

**macOS**
1. 내려받은 `Tessera-macOS-0.9.16.dmg`를 열고 Tessera를 Applications 폴더로 끌어 놓습니다.
2. Tessera를 처음 열면 "확인할 수 없는 개발자" 안내가 뜹니다. **완료**를 누릅니다.
3. **시스템 설정 › 개인정보 보호 및 보안**의 맨 아래에서 Tessera 옆 **그래도 열기**를 누르고, 다시 묻는 창에서 **열기**를 누릅니다.

**Windows**
1. 내려받은 `Tessera-Windows-setup-0.9.16.exe`를 실행합니다.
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

## 이번 판에서 바뀐 점 (0.9.16)

각 줄 끝 〔 〕는 어디서 무엇으로 확인했는지입니다. '단위 시험'은 개발 맥에서 앱 코드 시험으로, '실 DB'는 시험용 맥의 DB 서버(PostgreSQL·MySQL·SQL Server·Oracle)로 확인했다는 뜻입니다.

### 바뀐 점
- **가져오기 창에 고급 선택이 생겼습니다.** 오류 행 건너뛰기(건너뛴 행은 거부 파일로) · 묶어 보내기 · N행마다 커밋 · 날짜 형식 지정 · 있으면 고치기(키 열 지정, 운영 연결은 한 번 더 확인)를 고를 수 있습니다. 있으면 고치기는 표 트리에서 연 가져오기에서만 됩니다 — 결과에서 연 가져오기는 다른 스키마·데이터베이스의 같은 이름 표를 고칠 수 있어 막습니다. 고르지 않으면 예전과 같습니다(오류가 나면 멈추고 모두 되돌림). 〔단위 시험 · 실 DB 4종(PostgreSQL·MySQL·SQL Server·Oracle US7ASCII 문자셋 고정 연결)〕
  - 'N행마다 커밋'으로 가져오다 멈추면 이미 커밋한 앞부분은 남습니다. 멈춘 뒤 요약에 확정·되돌림·거부 행 수가 나옵니다. 〔단위 시험〕
- **연결 설정 › 고급에 '연결 직후 실행할 SQL'이 생겼습니다(기본 꺼짐).** 켜면 새 세션마다 적은 문장을 보냅니다. 세션 설정 문장(ALTER SESSION·SET·USE)만 받고, 하나라도 실패하면 그 연결은 실패로 끝납니다. 〔단위 시험 · 실 DB 5종(PostgreSQL·MySQL·SQL Server·Oracle 19c thin·Oracle 11.2 thick·thin)〕
  - 연결 중에 취소하고 곧바로 다시 연결해도 앞 시도의 문장은 보내지 않습니다(여러 문장이면 남은 문장도). 연결하는 사이 이 SQL이나 켬을 다른 곳에서 바꾸면 연결하지 않고 다시 연결하라고 알립니다. 〔단위 시험〕
  - 이 SQL이 30초 안에 끝나지 않으면 연결은 실패합니다. 그 세션이 서버에서 끝나기 전에는 같은 서버·계정·데이터베이스로 연결 직후 SQL을 보내는 새 세션을 열지 않고 '잠시 뒤 다시 연결'을 알립니다(연결 직후 SQL을 끈 연결은 해당 없음). 〔단위 시험〕
- **표 오른쪽 클릭 › INSERT·UPDATE·DELETE 틀을 새 탭에 넣습니다.** 서버로는 아무것도 보내지 않습니다. SQL Server는 데이터베이스 자리를 빈칸 `[].[dbo].[표]`으로 둡니다 — 데이터베이스 이름을 채우기 전에는 서버가 문장을 받지 않습니다. 〔단위 시험〕
- **편집기 위에 이 탭이 실행되는 연결·계정·스키마가 보입니다.** 탭 이름도 바꿀 수 있습니다. 〔단위 시험 · 화면 사진은 확인 안 함〕
- **결과 칸의 BLOB이 그림(PNG·JPEG·GIF·WebP)이면 셀 보기에서 그림으로 보입니다.** 너무 크거나 깨진 그림은 예전처럼 16진수로 보입니다. 〔단위 시험 · 실제 BLOB 그림은 확인 안 함〕
- **창 위치·크기를 기억합니다.** 모니터를 뺐거나 배율이 바뀌었으면 보이는 곳으로 옮깁니다. Windows 소수 배율(125·150·175%)에서 최대화한 창도 단위 시험으로 확인했습니다. 〔단위 시험 · 실제 창 다시 열기는 확인 안 함〕
- **연결 목록 키보드:** F2 편집 · ⌘D(Windows Ctrl+D) 복제 · ⇧F10(메뉴 키) 행 메뉴 · Delete(⌘⌫) 삭제 확인. 〔단위 시험(실제 키 입력)〕
- **도움말 메뉴와 실행 오류 띠에서 진단 로그를 바로 내보낼 수 있습니다.** 〔단위 시험〕

### 고친 점
- **긴 SQL(200KB)에서 글자를 칠 때 더 빨라졌습니다.** 글자 하나 처리 14.9ms → 8.0ms(맥 배포 빌드 측정, 중간값). 〔개발 맥 측정 · Windows는 확인 안 함〕
- **결과 10만 행에서 검색·거르기·정렬이 빨라졌습니다.** 검색 글자 하나 465ms → 17ms, 정렬은 정렬하는 동안 메모리를 덜 씁니다(10만 행 × 긴 글 2KB: 210MB → 12MB). 〔개발 맥 측정〕
- **SQL Server: 문장 나누기를 SQL Server 규칙에 맞췄습니다.** 대괄호 안 `]]`, 겹친 블록 주석, `;` 뒤 같은 줄 주석을 한 문장으로 읽습니다. `;` 뒤 같은 줄 주석에 커서를 두고 실행하면 0.9.15처럼 아무것도 보내지 않습니다. 다른 DB는 예전과 같습니다. 〔단위 시험 · 실 DB(SQL Server 오류 위치)〕

### 알아 둘 점
- 연결 직후 SQL은 꺼진 채로 들어옵니다. 다른 곳에서 가져온 연결도 켬은 따라오지 않습니다(원문만).
- 연결 직후 SQL을 여러 줄로 적어 둔 연결은 0.9.15 이전 판으로 돌아가면 그 판에서 연결 편집을 저장하지 못할 수 있습니다(옛 판의 저장 검사가 줄바꿈을 막습니다). 〔확인 안 함〕
- 내려받는 파일 이름에 판 번호가 붙습니다(예: `Tessera-macOS-0.9.16.dmg`).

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
