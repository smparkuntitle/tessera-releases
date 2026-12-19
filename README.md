<!-- 게시할 때 자동으로 만들어지는 파일이에요. 여기서 직접 고치지 마세요. -->
<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Tessera 로고">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>모든 데이터를, 있는 그대로.</b><br>
  Oracle · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite · Redis · Valkey · Memcached를 한 앱에서 다뤄요.
</p>

<p align="center">
  최신 버전 <b>0.16.2</b> · 2026-12-19 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.2/Tessera-macOS-0.16.2.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.2/Tessera-Windows-setup-0.16.2.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.16.2/Tessera-Windows-offline-setup-0.16.2.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.16.2

SQL 작업을 이어 가면서 새 버전의 주요 변경점과 다운로드 진행률을 오른쪽 아래에서 확인할 수 있어요. See what’s new and follow the download in the lower right while you keep working on your SQL.

**좋아진 것**
- 업데이트 카드의 진한 외곽선을 얇은 테두리와 부드러운 그림자로 바꿨어요. 왼쪽 위 모서리에는 둥근 닫기 단추(×)를 두고, 주요 변경점은 최대 세 줄로 요약해요. 자세한 내용은 ‘릴리스 노트’에서 볼 수 있어요.
- A fine border and soft shadow frame the update card. The round close button (×) sits at the top left. Scan up to three highlights or open Release notes for details.
- 진행 단계에 따라 ‘지금 업데이트’나 ‘다시 시작하여 적용’ 단추가 카드 안쪽 너비를 가득 채워요. 업데이트를 미루려면 ‘지금 업데이트’ 아래의 ‘나중에’나 ‘이 버전 건너뛰기’를 선택할 수 있어요.
- Update now and Restart to apply span the width of the card. To postpone an update, choose Later or Skip this version below Update now.
- 다운로드를 시작하면 같은 폭의 카드(360px)에 진행률과 받은 용량, 전체 용량이 보여요. 높이 6px의 둥근 막대로 진행 상황을 한눈에 확인할 수 있어요. 저사양·가상 데스크톱(VDI) 모드에서는 그림자 대신 가는 경계선만 표시하고 유휴 상태에서 0 fps를 유지해요.
- The card stays 360 px wide during downloads. It shows the percentage, downloaded and total sizes, and a rounded 6 px progress bar. On low-end systems and virtual desktops (VDI), the card uses a simple border without a shadow and stays at 0 fps when idle.
- 긴 SQL 문서에서는 입력 지점 뒤의 토큰과 문장 위치를 필요할 때 갱신해요. 5만 줄(약 5.3 MB) 문서 앞부분의 편집 시간 중앙값이 1.98~2.35 ms에서 0.10~0.12 ms로 줄었어요. 0.16.1보다 약 17~24배, 0.16.0보다 약 29~36배 빨라졌어요. 문서 앞·중간·끝에서 한 번에 할당한 메모리는 최대 192 B였어요.
- Tessera now updates token and statement positions after an edit as needed. Near the start of a 50,000-line SQL document (about 5.3 MB), median edit times fell from 1.98–2.35 ms to 0.10–0.12 ms. That’s about 17–24 times faster than 0.16.1 and 29–36 times faster than 0.16.0. The largest single allocation was 192 B across edits at the start, middle and end.
- 이번 성능 수치는 M4에서 측정했어요. 두 시험 모두 매번 새 색인에서 한 번씩 편집했어요. 이번에는 연속 입력을 가정해 전체 본문 대조를 생략하고 가시 토큰과 현재 문장, 괄호 조회를 포함했어요. 전체 문서 검사 시간은 제외했고, 배율은 측정 조건이 다른 두 시험의 비교예요.
- These benchmarks ran on an M4. Each trial applied one edit to a fresh index. This version used the consecutive-input path, skipping the full-text comparison and including visible-token, statement and bracket lookups. Full document checks ran outside the timed section, and the ratios compare different test conditions.
- 결과 표를 복사할 때 여러 묶음의 행을 병렬로 변환해요. 10만 행×10열을 TSV·CSV·INSERT로 변환하는 시간의 중앙값이 10.18~10.78 ms에서 1.99~2.16 ms로 줄었어요. 0.16.1보다 약 4.7~5.4배, 0.16.0보다 최대 약 11배 빨라졌어요.
- Copying results now converts batches of rows in parallel. For 100,000 rows and 10 columns, median conversion times for TSV, CSV and INSERT fell from 10.18–10.78 ms to 1.99–2.16 ms. That’s about 4.7–5.4 times faster than 0.16.1 and up to 11 times faster than 0.16.0.
- 표본 값으로 구간을 나눠 병렬로 정렬해요. 10만 행 정렬 시간의 중앙값은 정수 0.87 ms, 텍스트 1.68 ms, 소수(Decimal) 2.21 ms로 0.16.1보다 각각 약 4.1배, 4.4배, 2.4배 빨라졌어요. 100만 셀 검색 시간의 중앙값은 0.56~0.85 ms였어요.
- Parallel sorting now uses sample values to divide rows into groups. Median sort times for 100,000 rows were 0.87 ms for integers, 1.68 ms for text and 2.21 ms for decimals, about 4.1, 4.4 and 2.4 times faster than 0.16.1, respectively. Median search times across a million cells were 0.56–0.85 ms.
- 인메모리 데이터 탐색 트리에 키 5,000개를 추가하는 데 0.32 ms, 폴더 하나를 펼쳐 150행을 표시할 목록을 만드는 데 0.006 ms가 걸렸어요. 중앙값 기준으로 0.16.1보다 각각 약 2배와 5.7배, 0.16.0보다 약 27배와 183배 빨라졌어요.
- In the in-memory data browser, adding 5,000 keys took 0.32 ms and rebuilding the visible list after expanding one folder to show 150 rows took 0.006 ms. Based on median times, adding keys was about twice as fast as in 0.16.1 and 27 times as fast as in 0.16.0. Rebuilding the list was about 5.7 and 183 times as fast, respectively.

**고친 것** — `Tab`으로 업데이트 주 단추에 초점을 맞춘 뒤 마우스를 올리거나 눌러도 안쪽의 흰색 2px 초점 띠가 가려지지 않아요. After you focus the main update button with `Tab`, its white 2 px inner focus ring stays visible when you hover over or press the button. 운영체제가 작업 스레드를 추가로 만들지 못해도 대량 복사·정렬·검색을 중단하지 않고 마칠 수 있어요. Large copies, sorts and searches can finish even if the operating system refuses to start another worker thread.

**알아 둘 점**
- 안전을 위해 이번 버전에서도 Memcached 쓰기(CAS 변경)와 `MONITOR` 실행은 비활성 상태로 유지해요.
- For safety, Memcached writes (CAS updates) and `MONITOR` remain disabled in this release.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.16.2.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.16.2.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
