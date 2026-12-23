<!-- 게시할 때 자동으로 만들어지는 파일이에요. 여기서 직접 고치지 마세요. -->
<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Tessera 로고">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>모든 데이터를, 있는 그대로.</b><br>
  Oracle · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite · ClickHouse · Redis · Valkey · Memcached를 한 앱에서 다뤄요.
</p>

<p align="center">
  최신 버전 <b>0.19.1</b> · 2026-12-23 · <a href="CHANGELOG.md">업데이트 노트</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">모든 버전</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.1/Tessera-macOS-0.19.1.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark.svg"><img src="assets/download-macos.svg" width="272" height="56" alt="macOS용 내려받기"></picture></a><br>
      <sub>Apple Silicon(M1 이상) 맥용이에요</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.1/Tessera-Windows-setup-0.19.1.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark.svg"><img src="assets/download-windows.svg" width="272" height="56" alt="Windows용 내려받기"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.19.1/Tessera-Windows-offline-setup-0.19.1.exe">폐쇄망(인터넷 없는 PC)용 받기</a></sub>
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

## 이번 버전 0.19.1

Valkey와 Redis 클러스터 및 관리형 서버리스 환경에서 연결이 실패하던 문제를 고쳤어요. 연결 화면에서 인증 방식, 클러스터 호스트와 포트, TLS를 설정하거나 SSL 옵션이 담긴 JDBC URL을 붙여 넣으세요. 키 브라우저에서는 한 번에 100~2,000개씩 조회하고, 이름의 일부만 입력해도 첫 구간을 넘어 검색할 수 있어요.

Valkey and Redis connections work again on clusters and managed serverless deployments. Choose authentication, enter the cluster host and port, and toggle TLS or paste a JDBC URL with SSL options. In the key browser, load 100 to 2,000 keys at a time and search beyond the first batch by typing part of a key name.

**고친 것** — Valkey나 Redis 클러스터에 직접 연결할 때 시드 주소 하나만 입력하면 Tessera가 샤드와 읽기 노드를 자동으로 찾아요. 관리형 서버리스 환경의 `6379`·`6380` 포트를 지원하고, 공유 프록시를 거치거나 노드 주소가 IP인 경우에도 TLS 연결에 필요한 서버 이름(SNI)을 보내요. 발견한 목록 밖으로 향하는 리다이렉트와 허용되지 않은 내부 주소로의 연결은 계속 차단해요. When you connect directly to a Valkey or Redis cluster, Tessera discovers shards and read replicas from a single seed endpoint. It supports ports `6379` and `6380` on managed serverless deployments and sends the TLS server name (SNI) for shared proxies and nodes listed by IP address. Tessera still blocks redirects to undiscovered nodes and connections to unauthorized internal addresses. 키 검색란에 `*`, `?`, `[` 같은 와일드카드 없이 `order`를 입력하면 `*order*`로 검색해요. 첫 구간에 일치하는 키가 없어도 다음 구간을 계속 스캔해요. 검색할 구간이 남았다는 안내가 보이면 [더 찾기]를 누르세요. [정확 조회]는 입력한 이름을 그대로 사용해요. Type `order` without wildcards such as `*`, `?` or `[` to search for `*order*`. The scan continues past empty batches even when the first batch has no matches. If a message says there are more keys to scan, choose [Find more]. [Exact get] uses the name exactly as you typed it.

**새로 생긴 것**
- 인메모리 연결 화면에서 [인증 없음], [비밀번호], [사용자 및 비밀번호] 중 하나를 선택하세요. 클러스터 모드에서도 호스트와 포트를 같은 줄에 입력할 수 있어요.
- In the in-memory connection form, choose [None], [Password] or [User and password] under Authentication. You can enter the host and port on the same line in cluster mode too.
- [일반] 탭의 [TLS / SSL 사용]을 선택하거나 `jdbc:redis:cluster://cache.example:6379?ssl=true` 같은 URL을 붙여 넣으세요. ElastiCache Serverless 호스트를 입력하면 TLS가 자동으로 켜져요. 연결에 실패하면 TLS, 인증, 클러스터 구성(토폴로지) 문제인지 서버에 도달할 수 없는지 알려 줘요.
- Select [Use TLS / SSL] on the [General] tab or paste a URL such as `jdbc:redis:cluster://cache.example:6379?ssl=true`. Entering an ElastiCache Serverless host turns on TLS automatically. Connection errors now distinguish TLS, authentication and cluster topology problems from an unreachable server.
- Valkey와 Redis 키 브라우저 상단의 [조회 개수]에서 한 번에 불러올 키 개수를 `100`, `200`, `500`, `1,000`, `2,000` 중에서 고르세요. 기본값은 `500`이에요.
- Use [Keys per scan] at the top of the Valkey and Redis key browser to load `100`, `200`, `500`, `1,000` or `2,000` keys at a time. The default is `500`.

**알아 둘 점**
- Valkey나 Redis 클러스터에 연결할 때는 노드 하나의 호스트와 포트만 입력해도 돼요. 여러 주소를 입력하려면 호스트 칸에서 쉼표로 구분하세요. 포트를 생략한 주소에는 포트 칸의 값을 사용해요.
- To connect to a Valkey or Redis cluster, enter the host and port of one node. For multiple nodes, separate addresses with commas in the host field. Addresses without a port use the value in the port field.
- 키 이름의 일부만 알면 검색란에 그대로 입력하세요. 이름 전체를 알고 있다면 [정확 조회]로 해당 키만 열 수 있어요. 유형 필터를 사용하면 엔진이 한 번에 조회할 개수를 정해요.
- If you know part of a key name, type it in the search box. If you know the full name, use [Exact get] to open that key. When you filter by type, the engine sets the number of keys per scan.

전체 노트는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 설치와 업데이트

Apple·Microsoft 유료 인증서로 서명하지 않아, 처음 한 번은 운영체제가 확인을 물어요. 그다음부터는 새 버전이 나오면 앱이 알려 주고, 누르면 받아서 다시 시작해요.

<details>
<summary><b>macOS</b>에서 처음 열 때</summary>

1. `Tessera-macOS-0.19.1.dmg`를 열고 Tessera를 응용 프로그램 폴더로 옮겨요.
2. 처음 열 때 "확인할 수 없는 개발자" 안내가 뜨면 **완료**를 눌러요.
3. **시스템 설정 › 개인정보 보호 및 보안** 맨 아래 **그래도 열기** → **열기**.

</details>

<details>
<summary><b>Windows</b>에서 처음 설치할 때</summary>

1. Edge 경고가 뜨면 **[⋯] › 유지 › 그래도 계속**.
2. `Tessera-Windows-setup-0.19.1.exe`를 실행하고, "PC 보호" 창이면 **추가 정보 › 실행**.
3. 관리자 권한 없이 설치돼요. 인터넷이 없는 PC는 폐쇄망용으로 설치하고, 업데이트도 새 설치본을 덮어 설치해요.

</details>

## 지원 환경

<table>
  <tr><td><b>DB</b></td><td>Oracle 11.2 이상 · PostgreSQL · MySQL / MariaDB · SQL Server · SQLite · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>운영체제</b></td><td>macOS (Apple Silicon) · Windows 10·11 (64비트)</td></tr>
  <tr><td><b>화면 언어</b></td><td>한국어 · English</td></tr>
</table>
