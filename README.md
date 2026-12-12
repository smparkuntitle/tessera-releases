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
  최신 버전 <b>0.10.0</b> · 2026-12-12 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.10.0/Tessera-macOS-0.10.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.10.0/Tessera-Windows-setup-0.10.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.10.0/Tessera-Windows-offline-setup-0.10.0.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.10.0

Windows 원격·가상 데스크톱(VDI)에서 CPU 사용량을 한 번 더 크게 줄였고, 대용량 결과 정렬·Oracle 데이터 가져오기·여러 창 동시 저장 보호까지 함께 강화했어요.

**새로 생긴 것**
- 2만 행이 넘는 결과 표에서는 정렬·검색·필터 적용을 배경에서 처리해요. 계산하는 동안에도 표를 볼 수 있고, 표 아래 ‘정렬 중…’ 옆의 [취소]를 누르거나 조건을 바꿀 수 있어요. 셀을 고치는 중에 정렬이 끝나도 처음 편집을 시작한 행에 변경 내용이 반영돼요.
- 여러 Tessera 창에서 서로 다른 연결의 설정이나 비밀번호를 동시에 저장해도 서로 덮어쓰지 않아요. 연결 목록과 비밀번호 금고는 파일을 잠근 뒤 새 내용을 임시 파일에 적어 안전하게 교체해요. 저장 작업은 전용 대기열에서 처리해 저장 중에도 화면을 계속 사용할 수 있어요.

**좋아진 것**
- Windows 원격·가상 데스크톱(VDI)에서 소프트웨어 그리기(WARP)를 쓸 때 단색 영역을 더 빠르게 그리고, 윤곽선을 부드럽게 다듬는 작업은 필요한 영역에만 적용해요. 화면 배율 100%로 측정했을 때 앱 CPU 사용량이 글자 입력 시 33~36%, 결과 표 휠 스크롤 시 약 52% 줄었어요. 실행 시간 표시를 제외한 화면은 화소 단위로 같았어요.
- 표준(thin) 드라이버로 UTF-8(AL32UTF8) Oracle 서버에 데이터를 가져올 때 배열로 여러 행을 한꺼번에 넣어요. 10만 행을 가져오는 데 Oracle 11g XE에서 44.7초가 걸렸어요. 기존 방식을 쓴 Oracle 19c(US7ASCII)의 104.3초와 비교하면 약 2.3배 빠른 결과예요. 배열 삽입을 지원하지 않는 열이나 문자셋에는 자동으로 기존 방식을 써요. 오류 행 처리에서 [건너뛰고 거부 파일에 적기]를 고르면 실패한 묶음은 한 행씩 다시 시도해요.
- SSH 터널로 연결한 PostgreSQL에서 긴 조회를 취소할 때 쓸 보조 연결을 미리 준비해요. 시험 20회 중 19회는 0.1초 안에 취소 응답을 받았고, 20회 모두 같은 세션에서 다시 조회할 수 있었어요.
- Oracle 클라이언트(Thick) 연결에서도 서버에서 행을 가져올 때부터 보관할 행 수에 상한을 적용해 불필요한 전송을 줄였어요.

**고친 것** — Oracle 시간대 열에 날짜와 시각을 가져올 때 세션 시간대가 중복 적용돼 한국 시간 기준으로 9시간 일찍 저장되던 문제를 고쳤어요. `TIMESTAMP WITH TIME ZONE`은 원본 시각과 오프셋을 보존하고, `TIMESTAMP WITH LOCAL TIME ZONE`은 같은 시점을 세션 시간대에 맞춰 보여 줘요.

**알아 둘 점**
- 연결 목록과 비밀번호 금고의 동시 저장 보호는 `0.10.0`부터 적용돼요. `0.9.17` 이하 버전은 새 잠금 규칙을 따르지 않아요. 같은 데이터 폴더를 여러 창에서 사용한다면 모든 창을 `0.10.0`으로 업데이트한 뒤 저장해 주세요.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.10.0.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.10.0.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
