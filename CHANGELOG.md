# Tessera 업데이트 노트

## 0.20.0 — 2026-12-24
불필요한 서버 요청을 대폭 줄여 데이터베이스와 인메모리 저장소의 부담을 낮췄어요. 추가 요청 없이 쿼리 조회와 화면 표시에 각각 얼마나 걸렸는지 볼 수 있어요. `EXPLAIN ANALYZE`로 실행 계획을 확인하다가 중지할 수 있고, 앱 전반의 키보드 탐색과 초점 이동, 비밀번호 가림, 확인 창도 다듬었어요.

We’ve cut down on unnecessary server requests to ease the load on databases and in-memory stores. You can see how much time went into querying and how much went into drawing the results, with no extra requests. You can also stop `EXPLAIN ANALYZE` while it runs. We’ve improved keyboard navigation, focus, password masking and confirmation dialogs throughout the app.

### 새로 생긴 것
- SQL 결과 하단에서 [총] 시간과 [조회]·[화면] 시간을 나눠 볼 수 있어요. [총]을 누르면 [첫 행] 또는 [첫 묶음]을 받기까지 걸린 시간과 [수신], [준비 및 전달], [화면] 시간을 자세히 보여 줘요. 시간은 모두 앱에서 측정하므로 서버에 따로 요청하지 않아요.
- The SQL results footer shows [Total], [Query] and [Render] times. Click [Total] to see time to [First row] or [First batch], along with [Fetch], [Setup and handoff] and [Render]. Tessera measures these times locally without another server round trip.

![SQL 결과 하단에서 총 시간을 눌러 연 소요 시간 상세 내역](assets/v0200-timing-footer.webp)

- 인메모리 화면 하단에서도 [총], [엔진 응답], [화면] 시간을 나눠 볼 수 있어요. [엔진 응답]에는 연결과 서버 작업, 네트워크 전송, 응답 해석에 걸린 시간이 포함돼요.
- The in-memory store footer also breaks down [Total], [Engine response] and [Render] times. [Engine response] includes connecting, server work, network transfer and parsing the response.

![메모리 분석 화면의 큰 키 목록과 하단 소요 시간](assets/v0200-kv-timing-ux.webp)

- 실행 계획을 확인하는 중에 [중지]를 누르면 `EXPLAIN ANALYZE` 같은 작업의 중지를 서버에 요청해요. 계획을 가져오지 못하면 [오류 복사]로 오류 문구를 바로 복사할 수 있어요.
- Click [Stop] to request cancellation of a running operation such as `EXPLAIN ANALYZE`. If Tessera can’t retrieve the plan, use [Copy error] to copy the error message.

### 좋아진 것
- `WHERE` 없는 `DELETE`나 `UPDATE`의 확인 창을 열 때 자동으로 `SELECT COUNT(*)`를 보내지 않아요. 필요할 때 [영향 행 수 세기]를 누르고, 도중에 멈추려면 [세기 그만]을 누르세요.
- Opening the confirmation dialog for a `DELETE` or `UPDATE` without a `WHERE` clause no longer runs `SELECT COUNT(*)` automatically. Click [Count affected rows] when you need a count and [Stop counting] to interrupt it.

![조건 없는 DELETE 확인 창에서 필요할 때만 영향 행 수를 세는 단추](assets/v0200-dml-guard-optin.webp)

- Oracle에서 일반 조회를 보내기 전에 `ROWID`를 쓸 수 있는지 미리 묻지 않아요. 결과를 받은 뒤 편집에 필요할 때 확인하고, 같은 연결과 스키마에서 같은 테이블의 판별 결과를 최대 60초 동안 재사용해요.
- For ordinary Oracle queries, Tessera now checks whether it can use `ROWID` for editing only if needed after the results arrive. It reuses a successful check for the same table on the same connection and schema for up to 60 seconds.
- 창이 비활성화되거나 다른 탭으로 옮기면 인메모리 화면의 실시간 자동 갱신을 끄고, 대화창이 열려 있는 동안에는 잠시 멈춰요.
- In-memory screens turn off live automatic refreshes when the window loses focus or you switch tabs, and pause them while a dialog is open.
- 행 상세 폼, 사이드바, 다른 도구에서 설정을 가져오는 화면, 스키마 비교, 인메모리 화면에서 키보드로 초점을 옮기기 쉽게 하고 좁은 창의 배치를 다듬었어요.
- We improved keyboard focus and narrow-window layouts in the row detail form, sidebar, settings import, schema comparison and in-memory screens.
- 다국어 문구와 테마 색상 조회, 이력의 16진수 변환, 메모리 분석 표의 TSV 복사, 큰 스키마의 자동완성 메뉴 생성에 드는 메모리 할당과 반복 계산을 줄였어요.
- We reduced allocations and repeated work when looking up translations and theme colors, converting history data to hexadecimal (base 16), copying memory analysis tables as TSV and building autocomplete menus for large schemas.

### 고친 것
- 연결 실패 알림에서는 안전한 요약과 오류 코드만 먼저 보여 주고, 연결 창에서 원문을 펼쳐 볼 수 있어요. 연결 문자열의 비밀번호 등 자격 증명을 가리고, 토큰이나 비밀번호가 섞여 안전하게 가릴 수 없는 원문은 표시하지 않아요.
- Connection error banners and dialogs show a safe summary and error code first, and you can expand details in the connection dialog. Tessera masks credentials such as passwords in connection strings and withholds raw messages when it can’t safely hide a token or password.

![연결 실패 요약과 자격 증명을 가린 오류 원문](assets/v0200-conn-error-safe.webp)

- 작성 중인 스니펫을 `Esc`로 닫거나, 결과 편집에서 [전체 취소]를 누르거나, 구조 편집을 초기화할 때 저장하지 않은 변경을 버릴지 먼저 물어봐요.
- Tessera asks before discarding unsaved changes when you press `Esc` in the snippet editor, click [Discard all] in the results editor or reset structure edits.
- 메모리 분석의 큰 키 표에서 복사 단추 자리를 고정했어요. 행에 마우스를 올리거나 단추에 키보드 초점을 옮겨도 열 너비가 바뀌지 않아요.
- The table of large keys in memory analysis reserves space for the copy button. Column widths stay fixed when you hover over a row or move keyboard focus to the button.

### 알아 둘 점
- 커밋하지 않은 변경을 보호하기 위해 수동 커밋 탭이나 트랜잭션이 열린 탭에서는 영향 행 수를 셀 수 없어요. 조회가 표시 행 수 상한에 닿았거나 10초를 넘겼다면 편집을 저장한 뒤 자동으로 다시 조회하지 않아요. 저장한 값을 읽기 전용으로 보여 주고 새로고침을 안내해요. 그 밖에 안전하게 다시 실행할 수 있는 가벼운 조회는 저장 후 자동으로 새로고침해요.
- To protect uncommitted changes, counting is unavailable in manual-commit tabs and tabs with an open transaction. If a query reached the display row limit or took more than 10 seconds, saving edits leaves the saved values read-only and prompts you to refresh. Lighter queries still refresh automatically after saving when it’s safe to run them again.

## 0.19.2 — 2026-12-24
인메모리 저장소(Redis·Valkey·Memcached) 화면을 처음 쓰는 분도 한눈에 파악하도록 조건 선택과 실행 단추를 분리하고, 키 목록 너비를 끌어서 조절할 수 있게 다듬었어요. 메모리 분석에서 큰 키를 바로 열어 보거나 표를 복사하고, 관리형 서버리스 환경에서도 접두어별 사용량을 볼 수 있어요. 다크·라이트 모드 모두 [삭제] 단추를 또렷한 빨강으로 바꾸고 위험한 동작의 확인 창을 넓혔어요.

The in-memory store screens for Redis, Valkey and Memcached now separate settings from action buttons so you can find your way around on your first visit. Drag the divider to resize the key list. In Memory analysis, you can open large keys, copy tables and see usage by prefix even on managed serverless deployments. In both dark and light modes, [Delete] is now bright red, and confirmation dialogs for risky actions are wider.

### 고친 것
- 관리형 서버리스 환경에서 `MEMORY USAGE`를 지원하지 않아도 Redis와 Valkey의 메모리 분석에 접두어별 집계가 나와요. 값 크기(`value_bytes`)와 요소 수(`elements`)는 단위가 달라 따로 합산해요.
- Memory analysis for Redis and Valkey now shows totals by prefix even when a managed serverless deployment does not support `MEMORY USAGE`. Tessera adds up value sizes (`value_bytes`) and element counts (`elements`) separately.

### 새로 생긴 것
- 데이터 탐색에서 키 목록과 값 미리보기 사이의 경계선을 끌어 너비를 조절하세요. 경계선에 초점을 두고 `←`·`→`를 누르면 조금씩, `Shift+←`·`Shift+→`를 누르면 더 크게 움직여요. `Home`과 `End`로 최소·최대 너비를 선택하고, `Enter`를 누르거나 경계선을 두 번 클릭하면 기본 너비인 320px로 돌아가요. 정한 너비는 다음 실행에도 유지돼요.
- In the Data Browser, drag the divider between the key list and the value preview to resize the list. With the divider focused, use `←` and `→` for small steps or `Shift+←` and `Shift+→` for larger steps. Use `Home` and `End` for the minimum and maximum widths. Press `Enter` or double-click the divider to restore the default width of 320px. Tessera remembers the width the next time you open the app.

![키 목록과 값 미리보기 사이에 너비를 조절하는 경계선이 보이는 데이터 탐색 화면](assets/v0192-kv-browser.webp)

- 메모리 분석의 [큰 키 상위 50] 표를 키·노드·크기·동작 네 열로 정리했어요. 노드는 `Primary N1`처럼 역할과 번호로 표시해요. 행이나 [상세 보기]를 누르면 해당 키의 값이 열려요.
- The [Top 50 big keys] table on the Memory screen now shows four columns labeled Key, Node, Usage and Actions. Nodes appear by role and number, such as `Primary N1`. Click a row or [Show details] to open the key’s value.
- [행 복사]로 한 행을, [상위 키 복사]로 해당 단위의 큰 키 표 전체를, [접두어 표 복사]로 접두어별 집계 표를 복사하세요. 탭으로 열을 나눈 TSV 형식이라 스프레드시트에 바로 붙여 넣을 수 있어요.
- Use [Copy row] for one row, [Copy top keys] for the entire table of large keys in the selected unit, or [Copy prefix table] for the totals by prefix. Paste the tab-separated values (TSV) directly into a spreadsheet.

![단위별 접두어 집계와 큰 키 표의 상세 보기 및 복사 단추가 있는 메모리 분석 화면](assets/v0192-kv-memory.webp)

### 좋아진 것
- 인메모리 화면 상단에 한 줄 안내를 더하고 중복된 실행 단추를 정리했어요. 보기, 키 유형, 조회 개수, 표본 키, 제한 시간, 관찰 시간 같은 조건과 [찾기], [정확 조회], [표본 조사], [MONITOR 검토] 같은 실행 단추 사이에 세로 구분선과 여백을 넣었어요.
- A short tip at the top of each in-memory screen explains what you can do there. We removed duplicate buttons and grouped settings such as View, Type, Keys per scan, Sample keys, Time limit and Duration. Vertical dividers and spacing set the action buttons apart, including [Scan], [Exact get], [Sample] and [Review MONITOR].

![관찰 시간 선택과 MONITOR 검토 단추를 구분한 화면](assets/v0192-kv-monitor.webp)

- 다크·라이트 모드 모두 [삭제]처럼 주의가 필요한 단추는 빨간 바탕에 흰 글자로 대비를 높였어요. 삭제 확인 창은 [취소]에 먼저 초점이 가요.
- In both dark and light modes, buttons for destructive actions such as [Delete] now use white text on a solid red background for better contrast. [Cancel] gets focus first in deletion dialogs.
- 쓰기 잠금을 풀거나 콘솔 기록과 세션 키 목록을 비울 때, 미확정 기록을 정리할 때 확인 창이 열려요. 저장하지 않은 편집을 닫거나 다른 화면으로 이동할 때도 경고를 보여 줘요. 운영 환경에서 표본을 조사하거나 많은 키를 한꺼번에 조사하기 전에는 서버에 미칠 영향을 확인할 수 있어요.
- Tessera asks for confirmation before you unlock writes, clear console history or the session’s key list, or remove an unresolved record. It also warns you before you close an editor or leave a screen with unsaved changes. Before sampling in production or taking a large sample, you can review the potential impact on the server.

![취소 단추에 초점이 있고 삭제 단추가 빨간색으로 표시된 연결 삭제 확인 창](assets/v0192-danger-delete.webp)

### 알아 둘 점
- 운영 환경이거나 환경을 확인할 수 없으면 메모리 분석 화면과 복사한 표에서 키 이름과 접두어를 가려요. 가려진 키는 상세 보기와 개별 행 복사를 사용할 수 없어요. 표를 복사할 때는 수식으로 해석될 수 있는 값 앞에 작은따옴표를 붙여요.
- In production or when the environment is unknown, Tessera masks key names and prefixes in Memory analysis and in copied tables. You can’t open a masked key or copy its row individually. When you copy a table, Tessera adds a leading apostrophe to values that a spreadsheet might interpret as formulas.

## 0.19.1 — 2026-12-23
Valkey와 Redis 클러스터 및 관리형 서버리스 환경에서 연결이 실패하던 문제를 고쳤어요. 연결 화면에서 인증 방식, 클러스터 호스트와 포트, TLS를 설정하거나 SSL 옵션이 담긴 JDBC URL을 붙여 넣으세요. 키 브라우저에서는 한 번에 100~2,000개씩 조회하고, 이름의 일부만 입력해도 첫 구간을 넘어 검색할 수 있어요.

Valkey and Redis connections work again on clusters and managed serverless deployments. Choose authentication, enter the cluster host and port, and toggle TLS or paste a JDBC URL with SSL options. In the key browser, load 100 to 2,000 keys at a time and search beyond the first batch by typing part of a key name.

### 고친 것
- Valkey나 Redis 클러스터에 직접 연결할 때 시드 주소 하나만 입력하면 Tessera가 샤드와 읽기 노드를 자동으로 찾아요. 관리형 서버리스 환경의 `6379`·`6380` 포트를 지원하고, 공유 프록시를 거치거나 노드 주소가 IP인 경우에도 TLS 연결에 필요한 서버 이름(SNI)을 보내요. 발견한 목록 밖으로 향하는 리다이렉트와 허용되지 않은 내부 주소로의 연결은 계속 차단해요.
- When you connect directly to a Valkey or Redis cluster, Tessera discovers shards and read replicas from a single seed endpoint. It supports ports `6379` and `6380` on managed serverless deployments and sends the TLS server name (SNI) for shared proxies and nodes listed by IP address. Tessera still blocks redirects to undiscovered nodes and connections to unauthorized internal addresses.
- 키 검색란에 `*`, `?`, `[` 같은 와일드카드 없이 `order`를 입력하면 `*order*`로 검색해요. 첫 구간에 일치하는 키가 없어도 다음 구간을 계속 스캔해요. 검색할 구간이 남았다는 안내가 보이면 [더 찾기]를 누르세요. [정확 조회]는 입력한 이름을 그대로 사용해요.
- Type `order` without wildcards such as `*`, `?` or `[` to search for `*order*`. The scan continues past empty batches even when the first batch has no matches. If a message says there are more keys to scan, choose [Find more]. [Exact get] uses the name exactly as you typed it.

### 새로 생긴 것
- 인메모리 연결 화면에서 [인증 없음], [비밀번호], [사용자 및 비밀번호] 중 하나를 선택하세요. 클러스터 모드에서도 호스트와 포트를 같은 줄에 입력할 수 있어요.
- In the in-memory connection form, choose [None], [Password] or [User and password] under Authentication. You can enter the host and port on the same line in cluster mode too.
- [일반] 탭의 [TLS / SSL 사용]을 선택하거나 `jdbc:redis:cluster://cache.example:6379?ssl=true` 같은 URL을 붙여 넣으세요. ElastiCache Serverless 호스트를 입력하면 TLS가 자동으로 켜져요. 연결에 실패하면 TLS, 인증, 클러스터 구성(토폴로지) 문제인지 서버에 도달할 수 없는지 알려 줘요.
- Select [Use TLS / SSL] on the [General] tab or paste a URL such as `jdbc:redis:cluster://cache.example:6379?ssl=true`. Entering an ElastiCache Serverless host turns on TLS automatically. Connection errors now distinguish TLS, authentication and cluster topology problems from an unreachable server.

![클러스터 호스트와 포트, TLS 설정, 세 가지 인증 방식이 보이는 인메모리 연결 화면](assets/v0191-kv-connection.webp)

- Valkey와 Redis 키 브라우저 상단의 [조회 개수]에서 한 번에 불러올 키 개수를 `100`, `200`, `500`, `1,000`, `2,000` 중에서 고르세요. 기본값은 `500`이에요.
- Use [Keys per scan] at the top of the Valkey and Redis key browser to load `100`, `200`, `500`, `1,000` or `2,000` keys at a time. The default is `500`.

![키 이름이나 패턴을 입력하는 검색란과 조회 개수 다섯 가지가 보이는 키 브라우저](assets/v0191-kv-browser.webp)

### 알아 둘 점
- Valkey나 Redis 클러스터에 연결할 때는 노드 하나의 호스트와 포트만 입력해도 돼요. 여러 주소를 입력하려면 호스트 칸에서 쉼표로 구분하세요. 포트를 생략한 주소에는 포트 칸의 값을 사용해요.
- To connect to a Valkey or Redis cluster, enter the host and port of one node. For multiple nodes, separate addresses with commas in the host field. Addresses without a port use the value in the port field.
- 키 이름의 일부만 알면 검색란에 그대로 입력하세요. 이름 전체를 알고 있다면 [정확 조회]로 해당 키만 열 수 있어요. 유형 필터를 사용하면 엔진이 한 번에 조회할 개수를 정해요.
- If you know part of a key name, type it in the search box. If you know the full name, use [Exact get] to open that key. When you filter by type, the engine sets the number of keys per scan.

## 0.19.0 — 2026-12-23
새 연결 창에서 데이터베이스와 인메모리 저장소를 한 번에 검색하세요. 결과 표에서 셀을 골라 값의 분포를 살펴보고, 다른 연결의 표로 데이터를 바로 복사할 수 있어요. Search databases and in-memory stores in one place. Select cells to explore their distribution, or copy a table directly to another connection.

### 새로 생긴 것
- 사이드바에서 [연결 추가]를 누르면 공식 아이콘과 함께 데이터베이스 7종과 인메모리 저장소 3종이 보여요. 이름을 입력해 검색하거나 방향키로 이동한 뒤 `Enter`로 선택하세요.
- Choose Add connection in the sidebar to see 7 databases and 3 in-memory stores with their official icons. Type a name to filter the list or use the arrow keys, then press `Enter` to select an engine.

![새 연결 창의 검색란 아래에 PostgreSQL부터 SQLite까지 데이터베이스 7종과 Redis, Valkey, Memcached가 보이는 모습](assets/v0190-conn-picker.webp)

- Redis, Valkey, Memcached 연결 설정을 [일반], [SSH 터널], [TLS / mTLS], [고급 · 마스킹] 4개 탭으로 나눴어요. 호스트와 포트는 같은 줄에서 입력하고, 저장하기 전에 연결을 테스트할 수 있어요.
- Redis, Valkey and Memcached connections now have 4 tabs for General, SSH tunnel, TLS / mTLS and Advanced · Masking. Enter the host and port on the same line and test the connection before saving.

![새 Redis 연결의 일반 탭에서 단독 배포 방식과 세션 캐시의 호스트, 포트, 사용자, 데이터베이스를 설정하는 모습](assets/v0190-kv-connection.webp)

- 사이드바의 16px 아이콘과 창 상단의 연결 표시로 사용 중인 엔진을 구분하세요. 연결을 오른쪽 클릭하거나 `Shift+F10`을 누르고 [접속 정보]를 선택하면 주소를 복사하거나 연결 설정을 편집할 수 있어요.
- Identify the engine by its 16 px icon in the sidebar and the connection chip at the top of the window. Right-click a connection or press `Shift+F10` and choose Connection details to copy the endpoint or edit the connection.

![사이드바와 상단 연결 표시, 주문 MariaDB의 접속 정보와 주소 복사 단추](assets/v0190-sidebar-info.webp)

- 결과 표에서 셀을 선택하면 아래에 합계, 평균, 최솟값, 최댓값과 고유값 개수가 표시돼요. 한 열의 값이 어느 구간에 몰려 있는지 보려면 [분포 보기]를 누르세요.
- Select cells in a result grid to see the sum, average, minimum, maximum and distinct count below the grid. Choose Show distribution to see where values in a column cluster.
- 표를 오른쪽 클릭하고 [다른 연결로 복사…]를 선택하세요. 열려 있는 연결의 기존 표를 고르고 열을 맞추면 중간 파일 없이 데이터를 옮길 수 있어요. 행을 추가하거나 키가 같은 행을 갱신하고, 오류가 나면 되돌릴지 해당 행을 건너뛸지 정할 수 있어요.
- Right-click a table and choose Copy to Another Connection. Pick an existing table on an open connection and map the columns to transfer data without an intermediate file. Append rows or update matching keys, and choose whether to roll back on error or skip rejected rows.

### 좋아진 것
- Apple M4에서 키 5,000개로 폴더 트리를 처음 만드는 시간의 중앙값이 0.18.0의 0.286 ms에서 이번 후보의 0.113 ms로 60.5% 줄었어요.
- On an Apple M4, median time to build the folder tree for 5,000 keys fell by 60.5%, from 0.286 ms in 0.18.0 to 0.113 ms in this candidate.
- 같은 키를 목록에 추가하는 시간의 중앙값은 0.321 ms에서 0.080 ms로 75.0% 줄었어요. 관측한 차이는 같은 버전끼리 비교한 A/A 변동폭을 넘었지만, A/A 측정 자체의 편차가 커서 이 수치는 참고용이에요.
- Median time to add the same keys to the list fell by 75.0%, from 0.321 ms to 0.080 ms. The difference exceeded the variation in our same-version A/A comparison, but that comparison was too noisy to confirm a repeatable gain.
- 0.17.0과 비교한 후보 빌드에서 한글 검색 시간의 중앙값은 1만 셀에서 20.346%, 10만 셀에서 20.150% 줄었어요. 10만 셀 숫자 검색은 0.17.0보다 62.0%, 0.18.0보다 62.9% 짧았어요. 100만 셀 한글 검색에서는 일관된 단축을 확인하지 못했어요.
- Compared with 0.17.0, median Korean text search time in a candidate build fell by 20.346% across 10,000 cells and 20.150% across 100,000 cells. Numeric search across 100,000 cells took 62.0% less time than in 0.17.0 and 62.9% less than in 0.18.0. We found no consistent improvement for Korean text across 1,000,000 cells.
- Oracle 스키마 비교용 시험 데이터에서 양쪽 카탈로그 행을 수집해 스키마를 만드는 시간의 중앙값이 0.18.0의 2.633 ms에서 1.729 ms로 34.3% 줄었어요. 서버 응답을 기다리는 시간은 제외했어요.
- In a benchmark using sample Oracle catalog rows, building both schemas for comparison took a median of 1.729 ms, down 34.3% from 2.633 ms in 0.18.0. This excludes time waiting for the server.
- 서로 다른 SQLite 파일 사이에서 10만 행을 직접 복사하는 데 159.9 ms, CSV로 내보내고 다시 가져오는 데 303.5 ms가 걸렸어요. 직결 복사가 47.3% 짧았어요. 별도 측정에서는 각각 133.3 ms와 246.3 ms로 45.9% 짧았어요.
- Copying 100,000 rows directly between separate SQLite files took 159.9 ms, 47.3% less time than the 303.5 ms for CSV export and import. A separate run took 133.3 ms and 246.3 ms respectively, a 45.9% reduction.
- Release 빌드에서 두 테마의 브랜드 아이콘 20개를 미리 그리는 데 새 프로세스 5회 중앙값으로 3.56 ms가 걸렸어요. 캐시에서 다시 읽을 때 측정한 최대 단일 할당은 0 B였어요.
- In a Release build, pre-rendering the 20 brand icon slots across both themes took a median of 3.56 ms over 5 fresh processes. The largest allocation measured on a cached lookup was 0 B.
- 문서를 처음 수정할 때 한 번 동기화한 뒤에는 일반 타건 때마다 탭 정보를 다시 맞추지 않아요. 일반 입력 20회와 별도 1회 시험에서 모두 `BINDING_SYNCS == 0`을 확인했어요.
- After the first edit syncs the tab state, ordinary keystrokes no longer repeat that work. Both a 20-keystroke test and a separate 1-keystroke test recorded `BINDING_SYNCS == 0`.

### 고친 것
- SQLite나 PostgreSQL에서 SQL Server의 `varbinary` 열로 복사할 때 `NULL`과 바이너리 값을 함께 저장해도 형식 오류가 나지 않도록 고쳤어요.
- Fixed a type error when copying a mix of `NULL` and binary values from SQLite or PostgreSQL into a SQL Server `varbinary` column.
- 분포 그래프에서 구간 이름의 길이가 달라도 개수가 같은 막대는 높이가 같도록 고쳤어요.
- Bars with equal counts now have the same height even when their labels differ in length.
- 세션 모니터 위에 대화 상자가 열려 있는 동안 자동 새로 고침을 멈춰요. Oracle에서는 세션 목록을 읽을 수 있다는 사실만으로 제어 권한이 있다고 판단하지 않아요.
- Session Monitor pauses automatic refresh while a dialog is open. On Oracle, permission to read the session list alone no longer counts as permission to control sessions.

### 알아 둘 점
- 세션 모니터에서 다른 세션의 쿼리를 취소하거나 세션을 종료하는 기능은 이번 버전에서도 비활성 상태예요.
- Canceling another session’s query and terminating a session remain disabled in this version of Session Monitor.
- 같은 SQLite 파일 안에서는 표를 복사할 수 없고, 읽기 전용 연결과 ClickHouse는 대상으로 쓸 수 없어요. 복사 결과가 미확정으로 나오면 대상 표를 먼저 확인하세요. Tessera는 이때 자동으로 다시 보내지 않아요.
- Table copy cannot target the same SQLite file, a read-only connection or ClickHouse. If the commit outcome is unknown, check the destination table first. Tessera does not retry automatically.
- Windows에서 SQLite에 연결하고 마지막 입력 후 최소 12초를 기다린 뒤 유휴 상태를 65초씩 측정했어요. 두 버전을 번갈아 측정한 실제 대기 시간은 24.2~25.2초였어요. 이번 후보는 편집기에 포커스가 있을 때와 없을 때 각각 3회, 총 6회 모두 VSync 깨어남이 0회, UI 스레드 깨어남이 0회였고 화면은 0 fps였어요.
- We waited at least 12 seconds after the last input before measuring 65 seconds of idle time on Windows with SQLite connected. Actual waits across alternating runs of both versions were 24.2–25.2 seconds. In all 6 runs of this candidate, 3 each with and without editor focus, we recorded 0 VSync wakeups, 0 UI thread wakeups and 0 fps.

## 0.18.0 — 2026-12-22
세션 모니터에서 쿼리가 어떤 세션을 기다리는지 확인하세요. 같은 탭에서 두 결과 표의 셀을 비교하고, SQL을 고친 뒤 실행 계획이 어떻게 달라졌는지도 볼 수 있어요. See which session is holding up a query in Session Monitor. Compare two result sets cell by cell and see how the execution plan changes after you edit your SQL.

### 새로 생긴 것
- PostgreSQL, MySQL, MariaDB, Oracle(11g XE·19c), SQL Server, ClickHouse에 연결한 뒤 `Ctrl+Shift+M`(macOS `⌘⇧M`)으로 세션 모니터를 열어 보세요. 쿼리 메뉴와 명령 팔레트에서도 열 수 있어요.
- Open Session Monitor with `Ctrl+Shift+M` (`⌘⇧M` on macOS), from the Query menu or from the command palette. It supports PostgreSQL, MySQL, MariaDB, Oracle (11g XE and 19c), SQL Server and ClickHouse.
- 별도의 읽기 전용 연결로 세션을 조회해요. 작업 중인 트랜잭션은 그대로 유지되고, PostgreSQL에서 이미 실패한 트랜잭션(`25P02`)도 자동으로 롤백하지 않아요. ClickHouse를 제외한 다섯 데이터베이스에서는 권한이 허용하는 범위에서 어떤 세션이 다른 세션을 막고 있는지 차단 관계를 볼 수 있어요.
- A separate read-only connection collects session data. It leaves your transaction intact, even if it has already failed in PostgreSQL (`25P02`). On all five databases other than ClickHouse, the blocking tree shows which sessions hold up others, subject to your permissions.
- 직접 새로 고치거나 자동 새로 고침 간격을 선택하세요. 다른 탭으로 옮기거나 모니터 탭을 닫으면 주기적인 조회가 멈춰요. 앱을 종료할 때 모니터 탭은 복원 목록에 저장하지 않아요.
- Refresh manually or choose an automatic refresh interval. Polling stops when you switch away from the monitor tab or close it. Tessera leaves monitor tabs out of the saved session when you quit.

![PostgreSQL 세션 6개와 차단 관계를 보여 주는 세션 모니터. 세션 412를 기다리는 489를 선택해 주문 상태를 바꾸는 UPDATE 문을 펼친 모습](assets/v0180-session-monitor.webp)

- 한 탭에 결과가 두 개 이상 있으면 [비교]를 눌러 두 표를 셀 단위로 비교하세요. 결과 비교 탭에서 같음·변경·추가·삭제 건수와 바뀐 셀의 이전 값과 새 값을 볼 수 있어요. 한쪽 결과가 잘렸거나 일부만 로드됐다면 요약에 비교 범위가 표시돼요.
- With at least two results in one tab, choose Compare to see unchanged, changed, added and deleted row counts and the old and new values in each changed cell. The summary flags a limited comparison if either result was truncated or only partially loaded.
- 행은 행 번호나 키 열로, 열은 이름이나 위치로 맞출 수 있어요. 앞뒤 공백과 대소문자를 무시하거나 차이만 볼 수 있어요. A와 B를 바꾸고 다시 비교하거나 차이를 복사하거나 파일로 저장할 수 있어요.
- Match rows by position or key columns and columns by name or position. Ignore leading and trailing spaces or letter case, or show only differences. You can swap A and B, rerun the comparison, copy the differences or save them to a file.

![주문 정산 SQL과 주문 번호를 키로 비교한 결과. 같은 행 2개, 변경된 3행의 4칸, 추가와 삭제 각 1행, NULL에서 날짜로 바뀐 정산일](assets/v0180-result-diff.webp)

- 저부하 Apple M4에서 이번 버전의 Release 후보 빌드로 양쪽에 각각 10만 행×10열을 놓고 비교 계산을 5회씩 측정했어요. 입력 생성 시간을 뺀 중앙값은 행 번호 기준 5.29 ms, 정수 키 한 열 기준 44.44 ms, 앞뒤 공백과 대소문자를 무시한 문자 키 두 열 기준 106.25 ms였어요.
- On an Apple M4 under low load, we timed five comparisons per mode in a Release build of the candidate, with 100,000 rows and 10 columns on each side. Excluding input generation, median computation times were 5.29 ms by row position, 44.44 ms with one integer key and 106.25 ms with two text keys ignoring surrounding whitespace and case.
- 같은 탭에서 실행 계획을 두 번 이상 조회한 뒤 ‘직전 계획과 비교’를 켜면 직전 계획(A)과 현재 계획(B)의 비용, 시간, 예상 행 수, 전체 읽기와 주의 항목을 대조할 수 있어요. 노드마다 변경·추가·삭제를 표시해요. 단위나 실측 여부가 달라 직접 비교할 수 없는 지표는 이유를 알려 줘요.
- After requesting two plans in the same tab, choose Compare with previous plan to compare cost, time, estimated rows, full scans and warnings between the previous plan (A) and the current one (B). Markers identify changed, added and removed nodes. If units or measurement types differ, Tessera explains why a metric cannot be compared.
- ClickHouse 24.8에서 `EXPLAIN PLAN indexes = 1` 결과를 트리와 그래프로 볼 수 있어요. `ReadFromMergeTree` 노드에서 `PrimaryKey`의 키, 파트와 그래뉼 정보를 확인하세요. `EXPLAIN PIPELINE`은 원문 그대로 보여 줘요.
- View ClickHouse 24.8 `EXPLAIN PLAN indexes = 1` output as a tree or graph. The `ReadFromMergeTree` node shows `PrimaryKey` details including keys, parts and granules. Tessera preserves the original `EXPLAIN PIPELINE` text.
- 스키마 비교에서 일반 비고유 인덱스 생성(`CREATE INDEX`)과 데이터 손실 없이 `NULL`을 허용하거나 열 너비를 늘릴 수 있는 변경도 기본 내보내기에 포함해요. 새 표를 만드는 `CREATE TABLE`은 열 변경과 인덱스 생성보다 먼저 나와요.
- Schema comparison now includes ordinary non-unique indexes (`CREATE INDEX`) and safe column changes, such as allowing `NULL` or increasing column width, in the default export. `CREATE TABLE` statements come before column changes and index creation.
- 고유 인덱스, 표현식 인덱스, 부분 인덱스와 기본값이 아닌 정렬 규칙을 잃을 수 있는 열 변경은 기본 내보내기에서 제외해요. 이런 항목과 MySQL의 `VARCHAR` 너비 확대는 직접 검토해 주세요.
- The default export excludes unique, expression and partial indexes and column changes that could lose a non-default collation. Review these changes and MySQL `VARCHAR` widening manually.

### 좋아진 것
- Oracle에서 `CURRENT_SCHEMA`로 다른 소유자의 표 상세를 열 때 제약 조건의 기본 정보와 열 정보를 각각 하나의 뷰에서 읽어요. 외래 키가 있을 때만 참조 키를 조회해요.
- When you use `CURRENT_SCHEMA` to inspect another owner’s table in Oracle, Tessera reads constraint definitions and columns from separate views. It looks up referenced keys only when the table has foreign keys.
- LAN의 Oracle 19c에서 목록을 포함한 첫 전체 상세 조회는 0.17.0의 69.77초에서 이번 후보의 18.91초로 약 72.9% 짧아졌어요. 서로 다른 시점에 한 번씩 관측한 결과로, 서버 캐시나 부하의 영향은 분리하지 않았어요.
- On Oracle 19c over a LAN, the first full table detail request including the listing took 69.77 s in 0.17.0 and 18.91 s in this candidate, about 72.9% less time. We measured each version once at different times and did not isolate server cache or load effects.
- 같은 표에서 목록 조회를 뺀 후속 상세 조회 5회 중 4회는 155.9~263.7 ms, 나머지 1회는 4,669.7 ms였어요. 세그먼트 조회 권한이 없으면 크기를 `NoPrivilege`로 처리했고, 상세·세그먼트 조회 기록에 `ORA-01003`은 없었어요.
- Excluding the listing, four of five subsequent detail requests for the same table took 155.9–263.7 ms. The other took 4,669.7 ms. Missing segment privileges produced `NoPrivilege` for the size. The detail and segment logs contained no `ORA-01003` errors.
- 긴 SQL 문서를 편집할 때 문장 경계를 바뀐 부분부터 갱신해요. 저부하 Apple M4에서 0.17.0과 이번 후보의 Release 빌드를 번갈아 장면별로 각 25개 표본을 측정했어요. 5.3 MB 문서의 앞·중간·끝에서 시험한 9개 장면에서 타건 배치의 중앙값이 9.7~37.7% 줄고, 키 한 번을 누를 때 가장 큰 단일 메모리 할당이 192 B에서 128 B로 줄었어요.
- When you edit long SQL documents, Tessera updates statement boundaries incrementally. We alternated Release builds of 0.17.0 and this candidate on an Apple M4 under low load, collecting 25 samples per version per scenario. Across nine typing scenarios at the start, middle and end of a 5.3 MB document, median batch times fell by 9.7–37.7%. The largest single allocation per keystroke fell from 192 B to 128 B.
- 같은 교차 측정에서 SQL 5만 줄 전체를 문장으로 나누는 시간의 중앙값은 16.96 ms에서 13.80 ms로 18.7% 줄었어요.
- In the same alternating runs, the median time to split 50,000 lines of SQL into statements fell by 18.7%, from 16.96 ms to 13.80 ms.
- AMD GPU와 1920×1080 60 Hz 화면을 갖춘 Windows PC에서 SQLite에 연결하고 0.17.0과 이번 후보를 번갈아 측정했어요. 마지막 입력 후 최소 12초를 기다린 뒤 65초씩 측정한 이번 후보의 유휴 시험 6회 모두 화면 갱신 대기(VSync) 스레드와 UI 스레드가 깨어난 횟수는 각각 0회였고, 화면도 다시 그리지 않았어요(0 fps).
- On a Windows PC with an AMD GPU and a 1920×1080 display at 60 Hz, we connected to SQLite and alternated 0.17.0 with this candidate. We waited at least 12 seconds after the last input before each 65-second idle run. In all six candidate runs, the VSync and UI threads recorded zero wakeups and Tessera drew no frames (0 fps).
- 공개 README의 지원 데이터베이스 목록에 ClickHouse를 추가했어요.
- The public README now lists ClickHouse among the supported databases.

### 고친 것
- 세션 복원 기록을 스레드별로 분리해 병렬 시험에서 다른 복원 결과를 덮어쓰던 문제를 고쳤어요.
- Each thread now keeps its own session restore report, so parallel tests no longer overwrite each other’s results.
- PostgreSQL 로컬 터널에서 `localhost`의 IPv6 연결이 거절되면 세션 모니터의 보조 연결도 IPv4로 다시 시도해요.
- If a local PostgreSQL tunnel refuses the IPv6 connection to `localhost`, the monitor’s secondary connection retries over IPv4.
- Oracle 11g XE가 지원하지 않는 `FETCH FIRST`와 `CON_ID` 때문에 세션 모니터 조회가 실패하던 문제를 고쳤어요. 이 버전에서는 `ROWNUM`으로 행 수를 제한해요.
- Session Monitor now uses `ROWNUM` on Oracle 11g XE and avoids unsupported `FETCH FIRST` and `CON_ID` references that caused sampling to fail.
- ClickHouse 읽기 전용 검사기가 `EXPLAIN PLAN indexes = 1`을 잘못 차단하던 문제를 고쳤어요.
- The ClickHouse read-only check now accepts `EXPLAIN PLAN indexes = 1`.

### 알아 둘 점
- 안전을 위해 세션 모니터에서 다른 세션의 쿼리를 취소하거나 세션을 강제로 종료하는 기능은 이번 버전에서 꺼져 있어요. 직접 실행한 쿼리는 계속 취소할 수 있어요.
- For safety, Session Monitor cannot cancel another session’s query or terminate that session in this release. You can still cancel your own running query.
- ClickHouse에서는 현재 노드에서 해당 계정으로 볼 수 있는 실행 중 쿼리(`system.processes`)만 표시하고 락 차단 관계는 표시하지 않아요. SQLite와 인메모리 연결에서는 세션 모니터를 지원하지 않아요.
- For ClickHouse, the monitor shows only running queries visible to your account on the current node through `system.processes`. It does not show lock blockers. Session Monitor is unavailable for SQLite and in-memory connections.
- ClickHouse 스키마 비교는 계속 읽기 전용이에요. Memcached 쓰기(CAS 변경)와 `MONITOR` 실행도 계속 비활성 상태예요.
- ClickHouse schema comparison remains read-only. Memcached writes (CAS updates) and `MONITOR` execution remain disabled.

## 0.17.0 — 2026-12-20
이제 ClickHouse에 연결해 데이터를 조회하고 스키마를 비교할 수 있어요. 큰 결과 표를 붙여넣고 복사하는 시간이 줄고, Windows에서 입력을 기다릴 때 CPU를 덜 써요. Connect to ClickHouse to query data and compare schemas. Large pastes and copies are faster, and Tessera uses less CPU while idle on Windows.

### 새로 생긴 것
- 새 연결에서 ClickHouse를 선택하면 HTTPS 포트 `8443`, 데이터베이스 `default`, 인증서와 서버 이름 검증(`verify-full`), 읽기 전용이 기본으로 설정돼요. HTTPS는 SSH 터널로도 연결할 수 있어요. 암호화하지 않은 HTTP는 로컬 루프백에서만 허용해요.
- Choose ClickHouse in New connection to start with HTTPS on port `8443`, database `default`, certificate and hostname verification (`verify-full`) and read-only mode. You can also use HTTPS through an SSH tunnel. Plain HTTP is limited to local loopback connections.

![새 연결 창에서 선택한 ClickHouse 카드와 포트 8443, 데이터베이스 default, 고급 설정의 TLS verify-full과 읽기 전용 켜짐](assets/v0170-clickhouse.webp)

- 객체 탐색기에서 MergeTree 계열 표와 뷰, 사전을 찾아보고 표와 뷰의 데이터를 미리 볼 수 있어요. `EXPLAIN`으로 실행 계획을 확인하고, 스키마 비교로 두 데이터베이스의 차이를 읽기 전용으로 살펴보세요. 사전의 생성문은 연결 정보가 드러나지 않도록 이름만 남기고 정의를 생략해요.
- Browse MergeTree tables, views and dictionaries in the object explorer. Preview tables and views, inspect query plans with `EXPLAIN` and compare schemas in read-only mode. For dictionaries, Tessera shows the object name and omits the definition from the creation statement to protect connection details.
- 조회 결과는 `JSONCompactEachRowWithNamesAndTypes` 형식으로 차례로 받아요. 취소하면 `KILL QUERY`로 현재 사용자의 해당 쿼리만 중단하도록 요청해요. 읽기 전용 연결에서는 실행 전에 SQL을 검사하고 서버에도 `readonly=1`을 요청해요.
- Tessera streams results in `JSONCompactEachRowWithNamesAndTypes` format. Cancel sends a `KILL QUERY` request scoped to your query ID and user. On read-only connections, Tessera checks SQL before execution and sends `readonly=1` to the server.

### 좋아진 것
- Windows에서 화면이 가만히 있으면 화면 갱신 대기(VSync)와 커서 깜빡임을 멈춰요. 화면 스레드에서 2초마다 연결 프로필을 확인하던 작업을 없애고, 저장 등 주기적인 작업은 필요할 때만 깨워요.
- On Windows, Tessera pauses VSync waits and cursor blinking when the window is idle. The UI thread no longer checks connection profiles every two seconds. Periodic tasks such as saving wake only when needed.
- AMD GPU와 1920×1080 60 Hz 화면에서 SQLite에 연결한 뒤 0.16.2와 이번 버전을 장면별로 3쌍씩 번갈아 65초씩 측정했어요. 마지막 입력 후 12초 이상 기다리고 UI 자동화 도구를 연결하지 않은 상태에서 측정했어요. 65초당 프로세스 CPU 사이클은 편집기에 초점이 없을 때 448.2M에서 5.6M으로(약 80배), 편집기에 초점을 둔 화면에서 1,423.3M에서 5.1M으로(약 280배) 줄었어요.
- On a Windows PC with an AMD GPU and a 1920×1080 display at 60 Hz, we alternated three pairs of 65-second idle runs per scene against 0.16.2, with SQLite connected. We waited at least 12 seconds after the last input and left UI Automation detached. Process CPU cycles per 65 seconds fell from 448.2M to 5.6M with the editor unfocused (about 80×) and from 1,423.3M to 5.1M with the editor focused (about 280×).
- 이번 버전은 유휴 시험 6회 모두 0 fps였고, 화면 스레드와 VSync 대기 스레드가 깨어난 횟수도 0회였어요. Windows가 기록한 CPU 시간은 6회 중 5회가 0 ms였어요. 기록 간격은 15.625 ms로, 배율은 정밀 사이클 수로 계산했어요. 전력 소비량은 따로 측정하지 않았어요.
- In all six idle runs, Tessera drew 0 fps and recorded zero wakeups on both the UI and VSync threads. Windows reported 0 ms of CPU time in five runs. It records time in 15.625 ms increments, so the ratios use precise cycle counts. We did not measure power consumption.
- 아래 편집기·결과 표·인메모리·사이드바·ERD·이력 수치는 Apple M4에서 부하가 낮을 때 0.16.2와 이번 버전의 후보 빌드를 한 번에 하나씩 비교한 결과예요. Release 빌드에서 각 작업 구간을 쟀고, 별도 표시가 없으면 중앙값이에요. 배율은 반올림 전 값으로 계산했어요.
- The editor, results, in-memory, sidebar, ERD and history benchmarks below compare 0.16.2 with a preview build of this version. We ran Release builds one at a time under low load on an Apple M4. Times cover the specified operations and are medians unless stated otherwise. Ratios use unrounded values.
- 5.3 MB SQL 문서 끝에서 현재 문장 실행을 요청하는 시간의 95백분위가 5.61 ms에서 0.007 ms로 줄었어요. 색인을 만든 뒤 예열하고 쟀으며, 데이터베이스 실행 시간은 제외했어요. 실행 취소와 다시 실행에 보관하는 문자열의 메모리 예산은 64 MiB예요. 최근 5건은 예산을 넘어도 유지해요.
- At the end of a 5.3 MB SQL document, the 95th percentile for requesting execution of the current statement fell from 5.61 ms to 0.007 ms. We measured after indexing and warm-up, excluding database execution. Undo and redo now share a 64 MiB text budget. The latest five changes are kept even if they exceed it.
- 별도의 짧은 SQL에서 표 5,000개와 열 50,000개를 대상으로 `t.` 뒤에 열 이름을 제안하는 시간의 95백분위가 6.25 ms에서 0.15 ms로 줄었어요. 정렬과 상위 200개 선택을 포함하며, 중앙값 기준으로 약 42배 빨라졌어요.
- In a separate short query with 5,000 tables and 50,000 columns, the 95th percentile for column suggestions after `t.` fell from 6.25 ms to 0.15 ms. This includes sorting and selecting the top 200 matches. Median time improved by about 42×.
- 편집 가능한 표에 탭으로 구분한 5,000행을 붙여넣을 때 9열을 덮어쓰는 시간은 15,936 ms에서 8.2 ms로(약 1,953배), 10열짜리 행을 추가하는 시간은 1,733 ms에서 4.1 ms로(약 420배) 줄었어요.
- Pasting 5,000 tab-separated rows into an editable grid took 8.2 ms instead of 15,936 ms when overwriting nine columns (about 1,953× faster). Appending rows with ten columns took 4.1 ms instead of 1,733 ms (about 420× faster).
- 500 KiB JSON 셀을 스크롤할 때 프레임을 그리는 시간이 436 ms에서 0.29 ms로 줄었어요. 900×700 시험 창에서 각각 20프레임을 쟀고, 픽셀 단위 이동을 가상 목록의 행 단위 이동으로 바꿨어요. GPU 처리와 화면 출력은 제외했어요.
- When scrolling through a 500 KiB JSON cell, draw time per frame fell from 436 ms to 0.29 ms. We measured 20 frames per version in a 900×700 test window. Scrolling changed from pixel offsets to rows in a virtual list. GPU work and display time were excluded.
- 20만 행×10열 결과 문서를 닫을 때 해제 호출이 돌아오는 시간이 12.4 ms에서 0.007 ms로 줄었어요. 메모리 정리는 호출이 돌아온 뒤에도 이어질 수 있어요.
- For a result with 200,000 rows and ten columns, the call to release the document returned in 0.007 ms, down from 12.4 ms. Memory cleanup can continue after the call returns.
- 10만 행×6열 시험에서 복사 요청부터 시험용 클립보드에 기록하기까지의 전체 과정이 약 5.7~11.5배 빨라졌어요. 한 열은 4.61 ms에서 0.81 ms, INSERT 문은 16.15 ms에서 2.44 ms, 전체 표는 22.42 ms에서 1.94 ms로 줄었어요. 세 작업 모두 화면에서 복사 요청이 돌아오는 시간의 95백분위는 1 ms 미만이었어요.
- With 100,000 rows and six columns, total copy time through the test clipboard write improved by about 5.7–11.5×. Times fell from 4.61 ms to 0.81 ms for one column, 16.15 ms to 2.44 ms for INSERT statements and 22.42 ms to 1.94 ms for the entire grid. The 95th percentile for the UI request to return was under 1 ms in all three cases.
- 큰 표를 복사하는 동안 다른 앱이나 입력란에서 새로 복사하거나 잘라낸 내용을 감지하면, 늦게 끝난 복사가 클립보드를 덮어쓰지 않아요. 결과 폼에서 한글 등 입력기 조합을 확정하려고 `Enter`를 눌러도 편집이 닫히지 않아요.
- If Tessera detects a new copy or cut in another app or input field while a large grid copy is running, it discards the late result. In the result form, pressing `Enter` to confirm text with an input method keeps the field open for editing.

![고객별 등급과 잔액을 조회한 SQL, 결과 표 9행과 오른쪽 위의 클립보드 복사 완료 알림](assets/v0170-ux-perf.webp)

- 인메모리 작업대에 키 5,000개를 등록하는 시간이 59.6 ms에서 0.69 ms로 줄었어요(약 86배). Pub/Sub 목록이 1,000줄로 찬 상태에서 한 줄씩 추가하는 배치 처리도 약 12배 빨라졌어요.
- Registering 5,000 keys in the in-memory workbench took 0.69 ms, down from 59.6 ms (about 86× faster). Processing one-message batches in a full 1,000-line Pub/Sub buffer was about 12× faster.
- 지연을 20 ms로 설정한 로컬 TLS 모의 서버에서 500키 `SCAN`을 8번 실행했을 때 형식과 남은 유효 시간 정보가 빠지거나 틀린 행은 0건이었어요. 키 미리보기는 연결 초기화를 제외하고 5왕복에서 2왕복으로 줄었고, 2,000키 메모리 분석은 3.50초에서 0.70초로 약 5배 빨라졌어요.
- On a local mock TLS server with 20 ms of added latency, all eight `SCAN` runs over 500 keys returned complete, correct type and time-to-live data. Key previews took two round trips instead of five, excluding connection setup. Memory analysis of 2,000 keys fell from 3.50 s to 0.70 s (about 5× faster).
- 별도로 LAN의 실제 Redis 서버에서 매번 2,000키를 검사했어요. 메모리 분석과 자주 쓰는 키 분석을 각각 5회씩 실행해 10회 모두 10초 제한 안에 마쳤어요. 메모리 분석 결과는 최대 2,048행까지 표시해요.
- In a separate LAN test against a real Redis server, each run examined 2,000 keys. All ten runs finished within the 10-second limit, five each for memory and hot-key analysis. Memory analysis displays up to 2,048 result rows.
- 사이드바에서 객체 1만 개를 한 글자씩 입력해 필터링하는 시간이 입력당 0.67 ms에서 0.09 ms로 줄었어요(약 7.7배). 표 250개와 관계 1,000개가 있는 ERD는 배치가 약 1.7배, 1200×800 시험 창에서 이동과 확대·축소를 포함한 그리기가 약 2.1배 빨라졌어요.
- Filtering 10,000 sidebar objects as you type took 0.09 ms per keystroke, down from 0.67 ms (about 7.7× faster). With 250 tables and 1,000 relationships, ERD layout was about 1.7× faster. Drawing with pan and zoom in a 1200×800 headless test window was about 2.1× faster.
- 실행 이력 1만 건을 메모리에 불러오는 시간이 65.8 ms에서 1.50 ms로 줄었어요(약 44배). 검색하고 일치한 11건을 정렬하는 작업은 약 9.8배 빨라졌어요. 디스크 읽기, 복호화와 입력 대기 시간은 제외했어요.
- Loading 10,000 history entries into memory fell from 65.8 ms to 1.50 ms (about 44× faster). Searching and sorting the 11 matches was about 9.8× faster. These measurements exclude disk reads, decryption and the delay after typing.
- Oracle 스키마 비교에서 카탈로그 조회를 나눴어요. LAN에서 Oracle 19c에 연결해 표 5개와 4개가 있는 두 스키마를 연속 5회 비교한 결과, 시간 초과 없이 중앙값 0.805초, 첫 회이자 최장 기록은 24.691초였어요. 스냅샷 수집부터 변경 SQL 생성까지 쟀어요. Oracle XE에서도 3회 모두 마쳤어요.
- Tessera now splits catalog queries for Oracle schema comparisons. On a LAN, five consecutive comparisons of two Oracle 19c schemas with five and four tables finished without a timeout. The median was 0.805 s and the first run was the longest at 24.691 s. Timing covered snapshot collection through SQL generation. All three Oracle XE runs also finished.
- 연결 테스트를 바로 취소할 수 있고, 연결 값을 수정하면 이전 테스트 결과가 사라져요. 창의 × 단추로 종료해도 마지막 설정과 세션을 저장해요.
- Cancel a connection test immediately. Changing a connection setting clears the previous result. Closing the window with × saves your latest settings and session.
- 인메모리 작업대에서 키나 검색 조건을 바꿀 때 저장하지 않은 편집 내용을 보호해요. 쓰기 검토 창은 30초 유효 시간 중 남은 시간을 보여 주고, 만료되면 ‘다시 계획’을 선택할 수 있어요.
- The in-memory workbench protects unsaved edits when you switch keys or change the search. The write review shows how much of the 30-second window remains. Once it expires, choose Create new plan.
- Windows 화면 낭독기가 앱을 처음 열 때부터 연결 목록과 SQL 편집기의 초점을 따라갈 수 있도록 UI 자동화(UIA) 정보를 고쳤어요. 복사 알림과 닫기 단추, 연결 계열 선택 단추, 빈 결과 안내에도 읽을 수 있는 이름을 붙였어요.
- Windows screen readers can now follow focus from the connection list to the SQL editor on startup through UI Automation (UIA). The copy notification and its close button, connection family radio buttons and empty results guidance now have accessible names.

### 고친 것
- MySQL 8과 5.7, MariaDB에서 `lower_case_table_names=1`일 때 객체 트리와 상세 정보를 불러오다 문자 정렬 규칙이 충돌하던 문제(`ERROR 1271`)를 고쳤어요.
- Fixed a collation conflict (`ERROR 1271`) when loading the object tree and details on MySQL 8, MySQL 5.7 and MariaDB with `lower_case_table_names=1`.
- Oracle에서 `CURRENT_SCHEMA`를 바꾼 뒤 세그먼트 정보를 볼 권한이 없는 상태로 표 상세를 반복해서 열 때 발생하던 `ORA-01003`을 고쳤어요.
- Fixed `ORA-01003` when reopening table details after changing `CURRENT_SCHEMA` in Oracle without permission to read segment information.
- PostgreSQL 수동 커밋 모드에서 대량 조회 결과를 내보낼 때 불필요한 `BEGIN`을 보내지 않아요.
- Bulk query exports in PostgreSQL manual commit mode no longer send an unnecessary `BEGIN`.

### 알아 둘 점
- ClickHouse 스키마 비교는 읽기 전용이에요. 데이터 편집, ERD, 트랜잭션과 테이블 가져오기는 아직 지원하지 않아요.
- ClickHouse schema comparisons are read-only. Data editing, ERDs, transactions and table imports are not yet supported.
- Memcached 쓰기(CAS 변경)와 `MONITOR` 실행은 계속 비활성 상태예요.
- Memcached writes (CAS updates) and `MONITOR` remain disabled.

## 0.16.2 — 2026-12-19
SQL 작업을 이어 가면서 새 버전의 주요 변경점과 다운로드 진행률을 오른쪽 아래에서 확인할 수 있어요. See what’s new and follow the download in the lower right while you keep working on your SQL.

### 좋아진 것
- 업데이트 카드의 진한 외곽선을 얇은 테두리와 부드러운 그림자로 바꿨어요. 왼쪽 위 모서리에는 둥근 닫기 단추(×)를 두고, 주요 변경점은 최대 세 줄로 요약해요. 자세한 내용은 ‘릴리스 노트’에서 볼 수 있어요.
- A fine border and soft shadow frame the update card. The round close button (×) sits at the top left. Scan up to three highlights or open Release notes for details.
- 진행 단계에 따라 ‘지금 업데이트’나 ‘다시 시작하여 적용’ 단추가 카드 안쪽 너비를 가득 채워요. 업데이트를 미루려면 ‘지금 업데이트’ 아래의 ‘나중에’나 ‘이 버전 건너뛰기’를 선택할 수 있어요.
- Update now and Restart to apply span the width of the card. To postpone an update, choose Later or Skip this version below Update now.

![고객별 잔액 조회 결과 오른쪽에 둥근 닫기 단추와 변경점 세 줄, 릴리스 노트 링크, 지금 업데이트 단추가 있는 카드](assets/v0162-update-card.webp)

- 다운로드를 시작하면 같은 폭의 카드(360px)에 진행률과 받은 용량, 전체 용량이 보여요. 높이 6px의 둥근 막대로 진행 상황을 한눈에 확인할 수 있어요. 저사양·가상 데스크톱(VDI) 모드에서는 그림자 대신 가는 경계선만 표시하고 유휴 상태에서 0 fps를 유지해요.
- The card stays 360 px wide during downloads. It shows the percentage, downloaded and total sizes, and a rounded 6 px progress bar. On low-end systems and virtual desktops (VDI), the card uses a simple border without a shadow and stays at 0 fps when idle.

![SQL 결과 표 하단 도구줄 위에 64%, 22.4 MB / 35.1 MB, 진행 막대와 백그라운드 다운로드 안내가 표시된 카드](assets/v0162-update-progress.webp)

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

### 고친 것
- `Tab`으로 업데이트 주 단추에 초점을 맞춘 뒤 마우스를 올리거나 눌러도 안쪽의 흰색 2px 초점 띠가 가려지지 않아요.
- After you focus the main update button with `Tab`, its white 2 px inner focus ring stays visible when you hover over or press the button.
- 운영체제가 작업 스레드를 추가로 만들지 못해도 대량 복사·정렬·검색을 중단하지 않고 마칠 수 있어요.
- Large copies, sorts and searches can finish even if the operating system refuses to start another worker thread.

### 알아 둘 점
- 안전을 위해 이번 버전에서도 Memcached 쓰기(CAS 변경)와 `MONITOR` 실행은 비활성 상태로 유지해요.
- For safety, Memcached writes (CAS updates) and `MONITOR` remain disabled in this release.

## 0.16.1 — 2026-12-19
고객 정보를 보다가 주문 내역을 확인하고 돌아와도, 열어 둔 쿼리와 결과 표가 제자리에 있어요. Switch from customer records to orders and back. Your query tabs and results stay where you left them.

### 새로 생긴 것
- 이제 연결마다 작업 공간이 따로 있어요. 38px 높이의 제목줄에서 연결 칩을 선택하면 그 데이터베이스의 SQL 탭만 아래에 보여요. 칩에 마우스를 올려 탭 수와 저장하지 않은 변경 사항을 확인하고, 단축키나 명령 팔레트의 ‘연결 작업 공간으로 전환…’으로 다른 연결로 빠르게 이동할 수 있어요.
- Each connection has its own workspace. Select a chip in the 38 px title bar to see just that database’s SQL tabs below it. Hover over a chip to see the tab count and unsaved changes. Use keyboard shortcuts or the workspace switcher in the command palette to change connections.
- 탭을 오가도 결과 문서마다 스크롤 위치와 선택 영역, 열 너비를 기억해요. 앱을 다시 열면 연결별 쿼리 탭을 자동으로 복원하고, 0.16.0에서 저장한 세션도 읽을 수 있어요. 인메모리 작업 공간에서는 중복되는 탭 줄을 숨겨 상단을 두 줄로 정리했어요.
- Each result keeps its scroll position, selection and column widths as you switch tabs. Tessera restores query tabs by connection on startup and can open sessions saved in 0.16.0. In-memory workspaces hide the redundant tab row to keep the header to two rows.

![연결별 탭 수와 수정 표시가 있는 제목줄, 선택한 연결의 쿼리 탭과 고객별 잔액 조회 결과](assets/v0161-tab-in-tab.webp)

### 좋아진 것
- 앱을 사용하는 동안 새 버전을 확인하는 주기를 6시간에서 4시간으로 줄였어요. 기본 사이드바에서 작업 중인 창이 1100×680 이상이면 오른쪽 아래에 작업을 막지 않는 카드가 떠요. SQL 결과 하단 도구줄이나 인메모리 상태줄 위에 간격을 두고 표시해요. 빈 결과 안내가 보일 때는 기존처럼 1360×740부터 카드를 띄워요.
- While the app is active, Tessera checks for updates every four hours, down from six. With the default sidebar, working windows of 1100×680 or larger show a non-blocking card at the bottom right, clear of the SQL results toolbar or in-memory status bar. The empty results view keeps the 1360×740 threshold.

![SQL 결과의 행 추가 도구줄 위로 12px 간격을 두고 오른쪽 아래에 표시된 업데이트 카드](assets/v0161-update-card.webp)

- 큰 SQL 문서를 편집할 때 입력 지점 뒤의 토큰과 문장 위치를 제자리에서 갱신하고, 텍스트 변경 알림을 탭 변경 알림과 분리했어요. 5만 줄짜리 문서(약 5.3 MB) 앞부분에 한 글자를 입력할 때 가장 큰 단일 메모리 할당이 약 39.6 MB에서 256 B로 줄었어요. 테이블 500개와 열 5,000개로 측정한 자동완성 응답 시간은 절반가량 줄었어요.
- The editor updates token and statement positions in place and sends separate notifications for text and tab changes. The largest single allocation for a keystroke near the start of a 50,000-line SQL document (about 5.3 MB) fell from about 39.6 MB to 256 B. Autocomplete took about half as long with 500 tables and 5,000 columns.
- 큰 결과 표 복사를 백그라운드로 옮겼어요. 10만 행, 10열을 복사할 때 화면 처리에 쓴 시간은 1 ms 미만이었고, CSV와 TSV 변환 시간은 절반가량 줄었어요. 100만 셀에서 한글 검색은 약 19배, 10만 행에서 같은 값의 순서를 유지하는 텍스트 병렬 정렬은 약 4배 빨라졌어요.
- Large copies now run in the background. Copying 100,000 rows across 10 columns took under 1 ms of UI thread time, and CSV and TSV serialization took about half as long. Korean text search across a million cells was about 19 times faster. Stable parallel sorting by text was about four times faster on 100,000 rows.
- Redis와 Valkey는 TLS 설정을 캐시하고 한 요청 안에서 연결을 재사용해요. 키 이름으로 정확히 조회할 때 필요한 연결이 3개에서 1개로 줄었어요. 메모리와 핫키 분석 명령을 묶어 보내 2,000개 키를 분석하는 속도가 약 10~16배 빨라졌어요. 모의 지연 시험과 시간 제한을 늘린 LAN 진단에서 측정한 범위예요. 데이터 탐색 트리의 색인도 개선해 키 추가는 약 13배, 접기와 펼치기는 약 32배 빨라졌어요.
- Redis and Valkey cache TLS settings and reuse connections within each request. An exact key lookup now opens one connection instead of three. Pipelining made memory and hot key analysis about 10 to 16 times faster for 2,000 keys across simulated latency tests and LAN diagnostics with extended timeouts. Tree indexing made appending keys about 13 times faster and collapsing or expanding groups about 32 times faster.
- Oracle Thick 모드에서 한 번에 최대 512행을 받아요. LAN에서 10만 행을 받는 시간이 59.4초에서 17.4초로 줄었고(약 3.4배), 왕복 횟수는 1,002회에서 197회로 줄었어요. 스키마 비교용 카탈로그 조회를 나눠 기존 비교 결과를 유지하면서 Oracle 19c 초기 시험에서 15초 제한에 걸리던 조회를 마칠 수 있었어요. 네트워크와 서버 상황에 따라 여전히 시간 초과가 발생할 수 있어요.
- Oracle Thick mode now fetches up to 512 rows at a time. Fetching 100,000 rows over a LAN took 17.4 seconds, down from 59.4 (about 3.4 times faster), with 197 round trips instead of 1,002. Splitting catalog queries preserved schema comparison results and let queries that hit the 15-second limit in initial Oracle 19c tests finish. Timeouts can still occur depending on network and server conditions.
- 커서를 옮길 때 상태 표시줄 전체를 다시 계산하지 않아요. 객체 검색 결과가 1만 건이어도 화면에 필요한 약 12행만 그려요. 사용하지 않는 동안에는 연결 풀 점검 간격을 자동으로 늘려요. Windows 유휴 시험에서는 0 fps를 유지했어요.
- Moving the cursor skips a full status bar recalculation. Object search renders about 12 rows at a time even with 10,000 matches. Connection pool checks slow down automatically when idle. The Windows idle test held at 0 fps.

### 고친 것
- 업데이트 카드가 결과 표 하단 도구줄과 인메모리 상태줄을 가리던 문제를 고쳤어요. 좁은 창에서는 한 줄짜리 안내 띠를 오른쪽 작업 공간 안에만 표시해요. 띠와 카드가 바뀔 때 왼쪽 사이드바가 움직여 연결을 더블클릭하기 어려웠던 문제도 해결했어요.
- The update card no longer covers the results toolbar or the in-memory status bar. In narrow windows the single-line banner stays inside the workspace on the right. Switching between the banner and card now keeps sidebar connections in place during a double-click.
- Windows에서 캐시된 화면을 다시 사용할 때도 창 제어 단추가 사라지지 않도록 고쳤어요.
- Windows now keeps the window controls visible when reusing a cached view.

### 알아 둘 점
- 안전을 위해 이번 버전에서도 Memcached 쓰기(CAS 변경)와 `MONITOR` 실행은 비활성 상태로 유지해요.
- For safety, Memcached writes (CAS updates) and `MONITOR` remain disabled in this release.
- SQLite에서는 기존처럼 한 번에 셀 하나를 수정하거나 행 하나를 삭제할 수 있어요. 스키마 비교의 기본 내보내기에는 안전하다고 확인한 추가 DDL만 담아요.
- SQLite still supports editing one cell or deleting one row at a time. Schema comparison still exports only verified safe, additive DDL by default.

## 0.16.0 — 2026-12-18
Redis에서 키를 찾아 JSON 값을 확인하고, SQL 결과의 한 행과 대조해 보세요. 로컬 SQLite 파일을 열거나 두 데이터베이스의 스키마를 비교할 때도 같은 창에서 작업할 수 있어요. Find a Redis key, inspect its JSON value and compare it with a row from your SQL results. You can also open local SQLite files and compare database schemas in the same window.

### 새로 생긴 것
- 인메모리 데이터 탐색에서 편집을 시작하면 원본을 다시 읽어요. Redis와 Valkey는 `WATCH`와 `MULTI`로 충돌을 확인하고, 원본을 모두 확인한 Hash·Set·ZSet은 요소 하나씩 바꿀 수 있어요. 64 KiB를 넘는 값은 동의한 뒤 최대 1 MiB까지 불러와요. 확인창에서 승인한 작업은 한 번만 실행할 수 있어요.
- Starting an edit in the in-memory Data Browser reloads the original value. Redis and Valkey use `WATCH` and `MULTI` to guard against conflicting edits. You can update one Hash, Set or ZSet element at a time when the entire collection can be verified. Loading more than 64 KiB requires your consent, up to 1 MiB. Each confirmation authorizes one write.
- 메모리 분석에서 큰 키와 Memcached 슬랩을 살펴보고, 바이트와 항목 수처럼 단위가 다른 순위는 따로 읽을 수 있어요. 성능에서는 두 시점 사이의 명령 통계 변화와 지연 원인을 살펴보세요. 토폴로지에서는 클러스터 슬롯 16,384개 중 담당 노드가 있는 범위와 Sentinel 상태, 복제 지연을 확인할 수 있어요.
- Memory Analysis shows large keys and Memcached slabs, keeping rankings by bytes and item counts separate. Performance shows changes in command statistics between samples and helps diagnose latency. Topology shows coverage of all 16,384 cluster slots, Sentinel status and replication lag.
- 메시징에서 Pub/Sub 채널을 구독하거나 메시지를 발행하고, Streams 항목을 조회·추가·삭제할 수 있어요.
- In Messaging, subscribe or publish to Pub/Sub channels and browse, add or delete stream entries.

![예시 Redis 연결의 개요와 데이터 탐색을 한 장에 모은 화면. 지표 카드 여섯 개와 펼친 키 접두어 트리, 상품의 여러 줄 JSON 값](assets/v0160-inmemory-p1.webp)

- SQLite 3.49.1이 내장돼 있어 설치 없이 로컬 파일을 열고 트리에서 테이블을 찾을 수 있어요. 프로필 저장과 연결에는 운영체제의 암호 금고를 쓰지 않아요. 새 파일은 확인한 경로가 비어 있을 때만 만들어요. 읽기 전용 연결과 WAL 모드 동시 읽기를 지원해요.
- Built-in SQLite 3.49.1 lets you open local files and browse tables in the tree without installing anything. Saving and opening a connection bypasses the system keychain. Creating a file requires confirmation and fails if the path already exists. You can open files read-only and read concurrently in WAL mode.
- SQL Server 연결에서 다중 데이터베이스 탐색을 켜면 목록에서 데이터베이스를 전환하고 도구막대에서 현재 대상을 확인할 수 있어요. 전환 전에 보낸 요청의 늦은 응답을 무시하고, 다른 데이터베이스의 동명 테이블에 변경이 적용되지 않도록 막아요.
- Enable multi-database browsing for a SQL Server connection to switch databases from a list. The toolbar shows the active database. Tessera discards stale responses after a switch and prevents edits from reaching a table with the same name in another database.
- 스키마 비교(Schema Diff)에서 같은 종류의 연결 두 개를 선택해 카탈로그를 읽기 전용으로 비교하세요. PostgreSQL(16 이상 포함), Oracle(11g와 19c 이상 포함), MySQL/MariaDB, SQL Server, SQLite를 지원해요.
- In Schema Diff, select two connections of the same database type for a read-only catalog comparison. Supported engines include PostgreSQL (including 16 and later), Oracle (including 11g and 19c or later), MySQL/MariaDB, SQL Server and SQLite.

![예시 주문 데이터베이스 두 개의 SQLite 스키마 비교. 주문 금액 열의 정의 차이와 내보낼 추가 SQL, 별도로 펼친 빨간색 삭제 미리보기](assets/v0160-sqlite-diff.webp)

- 기본 내보내기에는 안전하다고 확인된 `CREATE TABLE`과 `NULL`을 허용하는 열의 `ADD`만 담아요. 삭제·변경·축소는 제외하고, 위험한 작업은 따로 확인해야 미리보기가 열려요. 비교 탭에서는 SQL을 실행할 수 없어요.
- The default export contains only verified additions such as `CREATE TABLE` and `ADD` for nullable columns. Drops, changes and narrowing conversions stay out of the export. Risky statements require a separate preview confirmation. The comparison tab cannot execute SQL.
- 앱을 열 때와 사용 중에 주기적으로 새 버전을 확인해요. 기본 사이드바에서 창이 1360×740 이상이면 오른쪽 아래에 작업을 막지 않는 카드가, 더 작으면 위쪽에 36px 띠가 나타나요. 사이드바를 넓히면 카드에 필요한 창 너비도 늘어나요. 오프라인에서는 알림을 띄우지 않아요.
- Tessera checks for updates in the background at startup and periodically while running. With the default sidebar, windows at least 1360×740 show a non-blocking card at the bottom right. Smaller windows use a 36 px strip at the top. A wider sidebar raises the width needed for the card. Offline checks stay silent.
- ‘나중에’를 선택하면 이번 실행 동안만 안내를 닫고, ‘이 버전 건너뛰기’를 선택하면 다음에 앱을 열어도 그 버전을 알리지 않아요. 재시작 직전에 설치 파일의 무결성과 경로를 다시 확인하고, 업그레이드가 끝나면 완료 알림을 한 번 보여 줘요.
- Choose Later to dismiss the offer for this session or Skip This Version to remember your choice across launches. Tessera rechecks the installer’s integrity and path just before restarting and shows a one-time notification after the upgrade.

### 좋아진 것
- 컬렉션 키의 내용을 미리 보고, 지원하는 서버에서는 `SCAN TYPE`으로 자료형을 골라 검색하세요. 접두어별로 키를 접고 펼치거나, 여러 줄로 강조한 JSON에 머리글이 있는 SQL 결과 한 행을 붙여 넣어 필드별로 대조할 수 있어요.
- Preview collection keys and filter by type with `SCAN TYPE` on supported servers. Expand and collapse key prefixes, then paste a SQL result row with headers to compare it field by field with highlighted, multiline JSON.
- 개요의 지표 카드 여섯 개에서 키 수·메모리·적중률 등을 확인하세요. 느린 명령은 인자를 가리고 실제 명령 이름을 보여 줘요. 단축키 표에 인메모리 명령 콘솔을 추가하고 기록 패널에서 같은 내용을 다시 그리는 작업을 줄였어요.
- Six Overview cards show key count, memory use, hit rate and more. Slow Commands shows command names while hiding arguments. The shortcut list now covers the in-memory console, and the history panel skips redundant redraws.

### 고친 것
- 쓰기 잠금을 풀면 탭의 자물쇠도 사라져요. 그리드 셀 양끝의 캐리지 리턴(`\r`), 줄 바꿈 없는 공백(NBSP), 전각 공백, 폭 없는 공백은 원본을 바꾸지 않고 화면에서만 구분해요.
- The tab padlock now disappears when you unlock writes. The grid marks carriage returns (`\r`), non-breaking spaces (NBSP), full-width spaces and zero-width spaces at cell boundaries without changing the stored text.

### 알아 둘 점
- 이 배포판에서는 안전을 위해 Memcached 쓰기(CAS 변경)와 `MONITOR` 실행이 비활성 상태로 잠겨 있어요.
- In this desktop release, Memcached writes (CAS edits) and `MONITOR` remain disabled for safety.
- SQLite는 `WITHOUT ROWID` 테이블도 지원해요. 그리드에서 행과 원본을 확인할 수 있을 때 키가 아닌 셀 하나를 수정하거나 행 하나를 삭제할 수 있어요. 삽입과 일괄 변경은 지원하지 않아요.
- SQLite supports `WITHOUT ROWID` tables. When the grid can identify a row and verify its original values, you can edit one non-key cell or delete one row. Inserts and bulk edits are unavailable.

## 0.15.1 — 2026-12-18
선택한 메뉴와 결과 탭을 코발트 블루로 표시해요. 인메모리 모니터링에서는 적중률이 떨어지거나 지연이 길어진 구간을 다섯 가지 색으로 구분할 수 있어요. Cobalt blue highlights the selected menu item and results tab. Five colors help you spot dips in cache hit rate and spikes in latency.

### 좋아진 것
- 다크·라이트 테마의 옥색 강조색을 차분한 코발트 블루(Cobalt Blue)로 바꿨어요. 글자와 버튼은 배경과 충분한 대비를 유지하면서, 오래 작업할 때 눈이 덜 피로하도록 주변의 색 강조를 줄였어요.
- Both themes now use cobalt blue in place of teal. Text and controls retain their contrast against the background, with fewer competing highlights to ease eye strain during long sessions.

![코발트 블루로 표시한 PostgreSQL 연결 메뉴의 새 쿼리 탭 항목과 결과 표 위의 결과, 실행 계획, 메시지 탭](assets/v0151-cobalt-ui.webp)

- 넓은 창에서는 Redis와 Valkey의 개요, 데이터 탐색, 명령 콘솔, 모니터링, 클라이언트, 느린 명령을 상단 탭으로 바로 열 수 있어요. 창이 좁아지면 같은 메뉴를 드롭다운에서 선택해요. Memcached에는 느린 명령 탭이 없어요.
- In a wide window, use the tabs at the top to switch between Overview, Data Browser, Command Console, Monitoring, Clients and Slow Commands for Redis and Valkey. The tabs collapse into a dropdown in narrower windows. Memcached omits Slow Commands.
- 적중률·처리량·네트워크 전송량은 값이 클수록 `빨강 → 주황 → 노랑 → 녹색 → 파랑`으로 표시해요. CPU 사용률·지연 시간·메모리 사용량은 값이 클수록 부담이 커져서 `파랑 → 녹색 → 노랑 → 주황 → 빨강` 순으로 바뀌어요.
- As hit rate, throughput or network traffic rises, the bars change from red to orange, yellow, green and blue. Higher CPU usage, latency and memory use indicate more load, so those bars run from blue through green, yellow and orange to red.
- 차트마다 가로 안내선 세 개를 넣고 막대 사이를 띄운 뒤 윗부분을 강조했어요. 현재 값과 최소·평균·최대 값을 MiB, KiB/s, k ops/s, ms, % 같은 단위로 읽고, 범례에서 다섯 색의 순서를 확인하세요.
- Three horizontal guides, gaps between bars and highlighted tops make heights easier to compare. Each chart shows the current value, minimum, average and maximum in units such as MiB, KiB/s, k ops/s, ms and %. A five-color legend shows which way the scale runs.

![모니터링과 느린 명령 두 화면을 한 장에 모은 예시. 상단 탭 여섯 개, 처리량과 구간 적중률, 지연 시간과 CPU 차트, 실행 시간대별 명령 수](assets/v0151-kv-charts.webp)

- 느린 명령에서는 서버 실행 시간을 1ms, 10ms, 100ms 기준으로 나눠 네 가지 색의 카드에 명령 수를 보여 줘요. 개요, 데이터 탐색, 명령 콘솔, 클라이언트와 상태줄도 여백과 경계를 다듬었어요. 쓰기 확인창에서는 화면 읽기 프로그램이 대상과 작업 요약, 경고, 확인 문구를 각각 읽어 줘요.
- Slow Commands groups server execution times into four color-coded cards with cutoffs at 1, 10 and 100 ms. We refined spacing and borders in Overview, Data Browser, Command Console, Clients and the status bar. Screen readers can now identify the target, action summary, warning and confirmation phrase separately before a write.

### 고친 것
- 팝업·드롭다운·자동완성 메뉴, 결과·실행 계획·메시지 탭과 행 편집 폼의 수정한 칸에서 한쪽만 굵은 테두리가 둥근 모서리를 따라 휘어 보이던 문제를 고쳤어요. 선택한 항목과 수정한 칸은 네 면의 두께를 1px로 맞추고 배경색으로 구분해요.
- Fixed curved edges caused by a thicker border on one side of popup, dropdown and autocomplete items, the Results, Execution Plan and Messages tabs, and edited fields in the row form. Selected items and edited fields now use an even 1 px border and a tinted background.

### 알아 둘 점
- 메모리 사용량, 처리량, 네트워크 전송량의 색은 최근 관측한 최댓값을 기준으로 정해요. 메모리 막대가 빨간색이어도 서버 메모리가 가득 찼다는 뜻은 아니에요.
- Memory, throughput and network traffic are colored relative to their highest recent reading. A red memory bar alone does not mean the server is out of memory.
- 가상 데스크톱(VDI)에서도 차트는 다중 샘플링(MSAA) 없이 그려요. 모니터링을 멈추거나 다른 탭으로 옮기면 유휴 차트는 다시 그리지 않아요(0fps).
- Charts render without multisample anti-aliasing (MSAA), including on virtual desktops (VDI). When you pause monitoring or switch tabs, idle charts stop redrawing (0 fps).

## 0.15.0 — 2026-12-18
Redis, Valkey, Memcached 연결을 SQL 연결 옆에서 열 수 있어요. 키가 언제 만료되는지 확인하고, 캐시 적중률이 떨어진 구간과 느린 명령을 살펴보세요. Open Redis, Valkey and Memcached alongside your SQL connections. Check when a key expires, spot dips in cache hit rate and investigate slow commands.

### 새로 생긴 것
- 사이드바에서 인메모리 연결을 열면 전용 작업 탭이 생겨요. 개요에서 서버 상태와 이상 징후를 확인한 뒤 데이터 탐색, 명령 콘솔, 모니터링, 클라이언트, 느린 명령으로 이동할 수 있어요. 열어 둔 SQL 탭과 트랜잭션은 그대로 유지돼요.
- Open an in-memory connection in the sidebar to get a dedicated workspace. Start in Overview to check server health and warnings, then switch to the data browser, command console, monitoring, clients or slow commands. Your SQL tabs and transactions stay in place.
- Redis와 Valkey에서는 SCAN으로 키를 조금씩 불러와요. 구분자로 묶인 키를 따라가거나 HSCAN, SSCAN, ZSCAN으로 해시, 집합, 정렬 집합 안을 검색하세요. Memcached는 정확한 키를 입력해 Meta 명령 mg로 조회해요.
- Redis and Valkey load keys in batches with SCAN. Browse keys by separator or search inside hashes, sets and sorted sets with HSCAN, SSCAN and ZSCAN. For Memcached, enter the exact key to look it up with the Meta command mg.
- 키를 선택하면 남은 시간(TTL)과 값을 확인할 수 있어요. 문자열 미리보기는 최대 64 KiB로 제한해요. JSON과 Gzip을 읽고 바이너리는 16진수(Hex)로 볼 수 있어요. 큰 값이 중간에 잘리면 JSON은 자동 판독으로, Gzip은 Hex로 전환해요.
- Select a key to check its time to live (TTL) and value. String previews are limited to 64 KiB. Inspect JSON and Gzip data or view binary values in hex. For truncated previews, JSON switches to automatic detection and Gzip switches to hex.

![SQL과 인메모리 연결 옆에 표시된 운영 Redis의 읽기 전용 잠금, 키 목록, 남은 시간과 상품 JSON 미리보기](assets/v0150-kv-workbench.webp)

- 명령 콘솔은 읽기 전용으로 시작해요. 쓰기가 허용된 대상에서 잠금을 풀고 실행 계획을 확인해야 만료 시간이 있는 새 키 한 개를 만들 수 있어요. Redis와 Valkey는 SET NX PX로 기존 값을 보호해요. Memcached의 add는 TLS와 별도 쓰기 승인이 필요하며 기본 연결에서는 차단돼요.
- The command console starts in read-only mode. On a target that allows writes, unlock it and confirm the plan to create one new key with an expiry. Redis and Valkey use SET with NX and PX to prevent overwrites. Memcached add requires TLS and separate write approval, so it is blocked on default connections.
- KEYS *, FLUSHALL, EVAL 같은 고위험 명령은 실행 전에 차단해요. 민감한 명령 인자와 클라이언트 정보는 가리고, 콘솔 이력은 현재 세션에 최대 100건만 남겨요.
- Tessera blocks high-risk commands such as KEYS *, FLUSHALL and EVAL before execution. It masks sensitive command arguments and client details and keeps up to 100 console entries in the current session.
- 모니터링에서는 최근 구간과 누적 적중률을 따로 보여 줘요. Redis와 Valkey의 Primary 합계에서 복제본은 제외해요. 느린 명령에서는 Redis의 SLOWLOG와 Valkey 8.1 이상의 COMMANDLOG 기록을 마이크로초(µs) 단위로 확인하고, 서버에 다시 요청하지 않고도 패턴별로 묶어 볼 수 있어요.
- Monitoring separates the latest interval’s hit rate from the cumulative rate. Primary totals for Redis and Valkey exclude replicas. The slow commands view preserves microsecond (µs) timings from Redis SLOWLOG and Valkey 8.1+ COMMANDLOG. Group the loaded records by pattern without querying the server again.

![모니터링, 명령 콘솔, 느린 명령 세 화면을 한 장에 모은 예시. Primary 합계와 구간·누적 적중률, 실행 계획과 세션 이력, 명령별 실행 시간](assets/v0150-kv-monitoring.webp)

- 인메모리 연결 설정은 SQL 프로필과 분리해 kv-profiles.json에 저장해요. 암호화 금고에서 데이터 서버, Sentinel, SSH 로그인, SSH 키, TLS 키의 비밀번호 다섯 항목을 새 세대로 함께 교체해요.
- In-memory connection settings live in kv-profiles.json, separate from SQL profiles. The encrypted vault rotates five secret slots together for the data server, Sentinel, SSH login, SSH key and TLS key.
- SSH 점프 서버를 통해 여러 노드에 연결할 때 허용된 주소와 TLS 서버 이름(SNI)을 확인해요. 상호 TLS 인증(mTLS)을 지원하고, 클러스터에서는 MOVED와 ASK 응답을 따라가며 복제본을 구분해요. Sentinel 장애 전환을 감지하면 쓰기를 다시 잠그고 이전 실행 계획을 무효화해요.
- When connecting to multiple nodes through an SSH jump host, Tessera checks allowed addresses and TLS server names (SNI). It supports mutual TLS (mTLS), follows MOVED and ASK redirects in clusters and distinguishes replicas. A detected Sentinel failover locks writes again and invalidates the previous plan.

### 좋아진 것
- MariaDB에서 시퀀스(SEQUENCE)를 목록과 검색으로 찾고, 다음 번호를 쓰지 않고 SHOW CREATE SEQUENCE로 정의를 확인하세요. 이력을 관리하는 SYSTEM VERSIONED 테이블에는 표식을 붙이고 결과 표에서 편집을 막아요.
- Browse and search MariaDB sequences. SHOW CREATE SEQUENCE displays the definition without consuming the next number. Tessera marks SYSTEM VERSIONED tables and blocks edits in the results grid.
- Oracle에서는 시스템 스키마를 숨겨도 현재 스키마(CURRENT_SCHEMA)가 보여요. 패키지 명세(PACKAGE_SPEC)와 본문(PACKAGE_BODY)을 따로 탐색하고 각각의 DDL을 열 수 있어요.
- In Oracle, CURRENT_SCHEMA stays visible even when system schemas are hidden. Browse package specifications (PACKAGE_SPEC) and bodies (PACKAGE_BODY) separately and open the DDL for each.
- 결과 표는 한 화면을 그리는 동안 보이는 행의 정보를 재사용해요. 모니터링의 계단형 차트는 사각형으로 그려 다중 샘플링(MSAA)이 필요 없어요. 모니터링을 멈추거나 탭이 비활성 상태가 되면 유휴 상태에서 차트를 다시 그리지 않아요.
- The results grid reuses visible row information within each frame. Monitoring draws stepped charts with rectangles, avoiding multisample anti-aliasing (MSAA). Idle charts stop redrawing when you pause monitoring or switch away from the tab.

### 고친 것
- 붙여넣기를 기다리는 사이 편집 내용이 바뀌었다가 원래 값으로 돌아와도 이전 붙여넣기가 적용되지 않아요. SQL 편집기에서 대상을 바꾸면 이전 대상의 자동완성 후보가 늦게 도착해도 표시하지 않아요.
- A pending paste is discarded if you edit a value and then change it back. After you switch targets in the SQL editor, late autocomplete suggestions from the previous target are discarded too.
- 900×560 크기의 창에서도 긴 제목이 검색이나 창 제어 버튼을 가리지 않아요.
- Long titles no longer cover search or window controls in a 900×560 window.

### 알아 둘 점
- 기존 키 편집, 메모리 분석, 노드 연결 구조 보기, 메시징은 후속 버전에서 확장할 예정이에요. SQL Server 한 연결에서 여러 데이터베이스를 오가는 화면도 이후에 제공할 예정이에요.
- Editing existing keys, memory analysis, topology views, messaging and switching between databases within a SQL Server connection are planned for future releases.

## 0.14.0 — 2026-12-17
PostgreSQL 연결 하나로 여러 데이터베이스를 오가며 작업할 수 있어요. 결과 표에서는 여러 행을 함께 고르고 값 끝에 숨은 공백도 확인할 수 있어요. Switch between databases on a single PostgreSQL connection. In the results grid, you can select multiple rows and spot trailing spaces.

### 새로 생긴 것
- PostgreSQL 연결을 펼치면 같은 서버에 있는 여러 데이터베이스가 보여요. 연결 → 데이터베이스 → 스키마 → 객체 순서로 펼쳐 보거나 작업할 데이터베이스를 바꿀 수 있어요. 외부 테이블과 분할 인덱스도 목록과 검색 결과에 나타나요.
- Expand a PostgreSQL connection to see the databases on that server. Browse from connection to database to schema to object, or switch to another database. Foreign tables and partitioned indexes now appear in the list and search results.

![매장 관리 연결 아래의 postgres와 posdev, posdev의 스키마와 테이블, 도구 모음과 탭, 상태 줄에 표시된 현재 데이터베이스](assets/v0140-multidb.webp)

- 도구 모음과 상태 줄, 탭에서 현재 데이터베이스를 확인할 수 있어요. 다른 데이터베이스로 바꿔도 이전에 열어 둔 결과 표의 변경 사항이 새 데이터베이스에 잘못 저장되지 않도록 막아 줘요.
- Check the current database in the toolbar, status bar or tab. When you switch databases, Tessera prevents edits in an earlier results grid from being saved to the wrong database.

### 좋아진 것
- 결과 표에서 [행 추가]를 누르면 새 행으로 이동해 첫 칸부터 바로 입력할 수 있어요. 행 번호를 클릭해 한 행을 고르거나, Ctrl(맥에서는 Cmd)을 누른 채 클릭해 떨어진 행을 하나씩 더 고르세요. Shift를 누르면 연속된 행을 선택해요. 선택한 행을 한꺼번에 복사하거나 복제하거나 삭제할 수 있어요. SQL 편집기에서도 줄 번호를 끌어 여러 줄을 선택할 수 있어요.
- Choose [Add row] in the results grid to start typing in the first cell of the new row. Click a row number to select it, Ctrl-click (Cmd-click on Mac) to add nonadjacent rows, or Shift-click to select a range. You can copy, duplicate or delete the selected rows together. In the SQL editor, drag across line numbers to select multiple lines.
- 값 앞뒤의 공백은 가운뎃점(·)으로 보여요. 예를 들어 `'text       '`처럼 끝에 공백이 일곱 개 있으면 셀 오른쪽에도 공백 표시가 나타나요. 좁은 셀을 편집할 때는 넓은 한 줄 입력창이 셀 위에 떠서 첫 글자부터 볼 수 있어요. 편집하거나 필터를 적용하고 복사하거나 저장해도 뒤쪽 공백은 그대로 남아요.
- Middle dots (·) mark leading and trailing spaces. A badge on the right also flags trailing spaces, like the seven in `'text       '`. When you edit a narrow cell, a wider single-line field opens over it so you can see the start of the value. Editing, filtering, copying and saving preserve trailing spaces.

![여러 행을 선택하고 새 행을 추가한 결과 표와 공백 일곱 개가 보이는 한 줄 입력창](assets/v0140-grid-ux.webp)

- Windows PC 한 대에서 소프트웨어 렌더링(WARP)으로 0.13.0과 이번 버전을 다섯 번씩 번갈아 비교했어요. 10만 행 조회를 마친 뒤 결과 표를 처음 보여 줄 때 전체 화면을 다시 그린 횟수가 200회 중 200회에서 200회 중 0회로 줄었어요. 처음 갱신한 화면 면적은 평균 53% 줄었어요.
- We alternated between 0.13.0 and this version in five paired tests on one Windows PC using software rendering (WARP). When the grid first appeared after a 100,000-row query, full-screen redraws dropped from 200 out of 200 to 0 out of 200. The first update covered 53% less screen area on average.
- 다섯 쌍의 측정에서 평균 CPU 사용량이 얼마나 줄었는지 중앙값으로 비교했어요. 결과 표와 연결 목록에서 마우스 포인터를 행 사이로 옮길 때 각각 34%와 40%, 객체 트리를 60Hz로 스크롤할 때 26%, 10만 행을 조회할 때 25%, 설정 창을 열고 닫을 때 19% 줄었어요.
- Across the five pairs, the median reduction in average CPU use was 34% when moving the pointer between grid rows, 40% when moving between connections, 26% when scrolling the object tree at 60 Hz, 25% when querying 100,000 rows and 19% when opening and closing Settings.

### 고친 것
- 결과 표에서 아무 값도 입력하지 않은 새 행이 뜻하지 않게 저장되거나 행 번호를 다시 클릭하면 편집이 막히던 문제를 고쳤어요.
- Tessera no longer saves untouched blank rows by mistake or blocks editing when you click a row number again.
- PostgreSQL에서 일반 테이블로 데이터를 가져올 때 스키마 이름을 생략해도 올바른 테이블을 찾으면 가져오기를 계속해요.
- PostgreSQL imports now proceed when you omit the schema name and PostgreSQL resolves the name to a regular table.

### 알아 둘 점
- 한 연결에서 여러 데이터베이스를 트리로 탐색하는 기능은 PostgreSQL부터 지원해요. SQL Server 등 다른 데이터베이스는 기존 연결 방식을 그대로 사용해요.
- PostgreSQL is the first to support browsing multiple databases in one connection tree. SQL Server and other databases still use their existing connection methods.
- 원격 가상 데스크톱(VDI)에서는 네트워크와 화면 전송 방식에 따라 체감 속도가 달라질 수 있어요. 큰 결과 표를 빠르게 스크롤할 때의 CPU 사용량은 다음 버전에서 더 줄여 나갈게요.
- On a remote virtual desktop (VDI), performance depends on your network and how the desktop streams the screen. In the next version, we’ll work on reducing CPU use further when scrolling quickly through large results.

## 0.13.0 — 2026-12-15
테이블 관계도(ERD)에서 여러 테이블의 구조와 연결을 한눈에 볼 수 있어요. Windows 가상 데스크톱에서는 SQL 입력과 탭 전환이 더 빨라졌어요. Explore tables and their relationships in a new diagram view. Typing SQL and switching tabs are faster on Windows virtual desktops.

### 새로 생긴 것
- Oracle, PostgreSQL, MySQL, SQL Server에서 테이블을 오른쪽 클릭하고 [관계도(ERD) 보기]를 선택하세요. 여러 테이블을 함께 선택하거나 스키마 전체의 관계도를 열 수도 있어요. 테이블이 많은 스키마에서는 연결이 많은 테이블부터 보여 줘요.
- In Oracle, PostgreSQL, MySQL and SQL Server, right-click a table and choose [View ERD]. You can also open a diagram for several selected tables or an entire schema. In large schemas, the most connected tables appear first.
- 주문이 어느 고객의 것인지 궁금하다면 주문 테이블에서 외래 키(FK)로 바로 연결된 테이블을 한 단계 펼쳐 보세요. 관계선을 선택하면 양쪽 열과 삭제 규칙이 아래에 나타나요. 이렇게 테이블 사이의 연결을 하나씩 따라갈 수 있어요.
- To see which customer placed an order, expand the orders table to show its immediate neighbors linked by foreign keys. Select a line to see the matching columns and the delete rule below the diagram. Follow the links one at a time to trace a path between tables.

![고객, 매장, 주문, 주문 항목, 결제 테이블의 키와 연결선, 선택한 주문과 고객의 외래 키 정보가 보이는 관계도](assets/v0130-erd.webp)

- 필요한 테이블을 선택하고 [통합 DDL 추출]을 누르면 테이블 정의를 한 번에 내보낼 수 있어요. [Mermaid 복사]를 누르면 현재 관계도를 문서에 붙여 넣을 수 있는 코드로 복사해요.
- Select the tables you need and choose [Export combined DDL] to export their definitions together. Choose [Copy Mermaid] to paste the current diagram into a document as Mermaid code.

### 좋아진 것
- Windows 가상 데스크톱에서 소프트웨어 렌더링(WARP)을 쓸 때 SQL 입력, 사이드바 클릭, 탭 전환, 설정 창 열기와 닫기에 더 빠르게 반응해요. 예를 들어 사이드바에서 연결을 클릭한 뒤 앱이 처음 응답하기까지 걸린 시간의 중앙값이 25.0ms에서 15.3ms로 줄었어요.
- On Windows virtual desktops using software rendering (WARP), Tessera responds faster when you type SQL, click the sidebar, switch tabs or open and close Settings. For example, the median time to the first app response after selecting a connection fell from 25.0 ms to 15.3 ms.
- Windows PC 한 대에서 0.12.1과 다섯 번씩 번갈아 비교했어요. 평균 CPU 사용량은 편집 중인 SQL에 글자를 입력할 때 56%, 사이드바 그룹을 펼치고 접을 때 40%, 설정 창을 열고 닫을 때 88% 줄었어요. 60Hz 화면에서 편집기와 결과 표를 스크롤할 때도 화면이 더 고르게 움직여요.
- In five paired tests against 0.12.1 on one Windows PC, average CPU use fell by 56% when typing in an already modified query, 40% when expanding and collapsing sidebar groups and 88% when opening and closing Settings. Scrolling in the editor and results grid is also smoother on a 60 Hz display.

### 고친 것
- 사이드바의 객체 목록 오른쪽에 스크롤바 자리를 따로 마련했어요. 이제 목록이 길어도 스크롤바가 개수나 예상 행 수를 가리지 않아요.
- The sidebar now reserves space for the scrollbar so object counts and estimated row counts stay visible even in long lists.

![스크롤바와 예상 행 수가 나란히 보이는 사이드바, 주문을 조회하는 SQL과 결과 표](assets/v0130-workspace.webp)

- SQL에 숫자를 입력할 때 관련 없는 자동 완성 목록이 뜨지 않아요. 설정 창을 닫고 편집기로 돌아오면 입력 커서가 바로 보여요.
- Typing numbers in SQL no longer brings up unrelated suggestions. The text cursor reappears as soon as you close Settings and return to the editor.

### 알아 둘 점
- 원격 가상 데스크톱(VDI)에서는 네트워크와 화면 전송 방식에 따라 체감 속도가 달라질 수 있어요. 큰 결과 표를 빠르게 스크롤할 때의 CPU 사용량은 다음 버전에서 더 줄여 나갈게요.
- On a remote virtual desktop (VDI), how fast the app feels depends on your network and how the desktop streams the screen. We’ll continue reducing CPU use when scrolling quickly through large results in future versions.

## 0.12.1 — 2026-12-14
Windows에서 창의 모든 모서리와 변을 잡고 크기를 조절할 수 있어요. 오래 작업하거나 앱을 잠시 쓰지 않을 때 디스크 쓰기와 불필요한 백그라운드 동작을 줄였어요. On Windows, you can now resize the window from all eight directions. Tessera writes less to disk and wakes up less often during editing and idle time.

### 고친 것
- Windows에서 창의 왼쪽 위·왼쪽 아래·오른쪽 아래 모서리나 왼쪽·오른쪽·아래쪽 변을 끌어도 창 크기가 바뀌지 않던 문제를 고쳤어요. 이제 여덟 방향 모두에서 크기를 조절할 수 있어요. 창을 최대화해도 화면 오른쪽 위 끝에서 닫기 단추를 누를 수 있고, 창의 최소 크기는 900×560으로 유지돼요.
- On Windows, dragging the top-left, bottom-left or bottom-right corner or the left, right or bottom edge now resizes the window. All eight directions work. You can still click the top-right corner of the screen to close a maximized window, and the minimum size remains 900×560.

### 좋아진 것
- 실행 기록이 1,000건 쌓이면 이후에는 200건씩 모아서 정리해요. 쿼리를 실행할 때마다 기록 파일 전체를 다시 쓰던 때보다 전체를 다시 쓰는 횟수가 99.5% 줄었어요. 목록과 검색에는 전과 같이 최신 1,000건만 보여요.
- Once query history reaches 1,000 entries, Tessera rewrites the full file every 200 queries, cutting full rewrites by 99.5%. The list and search still show only the latest 1,000 entries.
- 앱을 쓰지 않을 때는 0.12초마다 업데이트 확인 결과를 살피던 일을 멈추고 결과가 도착할 때까지 기다려요. 다른 창을 쓰는 동안에는 프로필 재확인을 잠시 멈추고, 진단 작업도 덜 자주 실행해요.
- Tessera now waits for update results instead of checking every 120 ms. Profile checks pause until you return to the window, and diagnostics run less often.
- 계속 입력할 때 세션을 자동으로 저장하는 간격을 5초에서 15초로 늘렸어요. 창을 닫아 앱을 종료할 때는 세션을 한 번만 저장해요. 설정이 그대로라면 설정 파일을 다시 쓰지 않아요.
- While you type continuously, Tessera saves your session every 15 seconds instead of every 5. Closing the window to quit saves your session once. Unchanged settings no longer trigger a disk write.

## 0.12.0 — 2026-12-13
결과 표에서 바뀐 내용을 한눈에 검토하고, macOS와 Windows의 화면 설정에 맞춰 테마를 자동으로 바꿀 수 있어요. Review edits above the grid and let Tessera follow your system theme.

### 새로 생긴 것
- 결과 표에서 값을 고치거나 행을 추가·삭제하면 표 위에 변경 건수가 나타나요. [변경 검토]를 눌러 커밋 전에 원래 값과 새 값을 비교해 보세요. [행 추가]는 편집 중에도 표 오른쪽 아래 같은 자리에 있어요.
- Choose [Review changes] above the grid to compare values before you commit. [Add row] stays in the bottom right as you edit.

![주문 조회 SQL과 결과 표에서 수정한 셀 두 개, 삭제할 행 한 개, 표 위의 변경 검토 단추가 보이는 화면](assets/v0120-workspace.webp)

- 설정의 [화면]에서 [시스템]을 고르면 macOS나 Windows가 밝은 모드와 어두운 모드 사이를 전환할 때 Tessera도 함께 바뀌어요. 한 가지 테마로 고정하려면 [다크]나 [라이트]를 고르세요.
- Under [Appearance], choose [System] to follow macOS or Windows, or select [Dark] or [Light] to keep one theme.

![설정의 화면 탭에서 다크, 라이트, 시스템 중 테마를 고르는 모습](assets/v0120-settings.webp)

- 데이터 가져오기 창을 원본 파일, 열 매핑, 적재 방식과 오류 처리의 세 구역으로 나눴어요. [기존 행 모두 삭제 후 적재]는 경고색으로 표시해요. 실행 전에 몇 행을 어떻게 넣을지, 오류가 나면 어떻게 할지, 언제 커밋할지 요약을 확인하세요.
- Import now groups file selection, column mapping and load options into three sections. [Replace all rows] stands out, and a summary shows how rows, errors and commits will be handled.

### 좋아진 것
- macOS 화면 갱신 대기 중 CPU: 0.211716% → 0.000477%
- macOS 200KB SQL 편집 시 탭 동기화 시간(36타): 632.5µs → 54.5µs
- Windows VDI(WARP) 200KB SQL 입력 CPU: 23.322% → 19.329%
- macOS에서 화면에 변화가 없으면 프레임 요청을 자동으로 멈춰요. 화면 갱신 기능만 따로 30초씩 세 번 측정한 중앙값으로, 유휴 CPU 사용량은 이전의 약 444분의 1이고 디스크 쓰기는 0 B였어요. 긴 SQL은 바뀐 부분만 탭에 반영해요.
- Windows 가상 데스크톱에서 소프트웨어 렌더링(WARP)을 사용하면 200KB SQL을 입력할 때 CPU 사용량이 약 17% 줄었어요. 화면 배율 100%에서 6번 측정한 중앙값이에요.
- On macOS, frame requests stop when the screen is idle. In a 30-second test of the refresh loop, CPU use fell to about 1/444 of its previous level, with 0 B written to disk. Long SQL documents sync only the edits. On Windows with WARP, typing in a 200 KB query used 17% less CPU.
- 메뉴와 목록에서 선택한 항목을 왼쪽 막대 대신 배경색과 테두리로 표시해요. 설정과 연결 등 대화상자 여섯 곳의 왼쪽 기준선을 맞추고, 900×560 창에서 글자를 130%로 키워도 읽기 쉽도록 항목을 줄바꿈해요.
- Spotlight처럼 명령 팔레트에 이름을 입력해 보세요. 지금 쓸 수 있는 명령이 먼저 나오고, 쓸 수 없는 명령에는 이유가 표시돼요.
- Menus and lists highlight the selected row with a background and outline. Six dialogs align labels on the left and wrap controls in narrow windows. The Spotlight-style command palette lists available commands first and explains why others are unavailable.

### 고친 것
- 큰 결과 표를 스크롤할 때마다 화면 기록이 메모리에 쌓이던 문제를 없앴어요. 20만 행을 오가며 10만 프레임 넘게 확인했을 때 이 기록이 차지한 메모리는 0 B였어요.
- 숫자 열은 제목과 값을 오른쪽에 맞춰요. 정수 기본 키(PK)와 주문 번호 같은 ID에는 천 단위 쉼표를 붙이지 않아요. SQL 편집기에서는 `>=` 같은 연산자를 입력한 두 글자 그대로 보여 줘요.
- Scrolling large results no longer accumulates frame records in memory. Numeric headers line up with their values, integer keys appear without thousands separators, and SQL operators such as `>=` stay as typed.

### 알아 둘 점
- 다시 연결했을 때 미커밋 변경이 사라졌다면 첫 줄에 사라진 SQL 문장 수가 표시돼요. 커밋 결과를 알 수 없다는 안내가 나오면 다시 실행하기 전에 실제 데이터를 조회해 주세요.
- Windows의 같은 WARP 시험에서 편집기를 마우스 휠로 스크롤할 때는 CPU 사용량이 52.338%에서 58.739%로 늘었어요.
- After reconnecting, the first line reports how many uncommitted statements were lost. If the commit outcome is unknown, check the data before you retry. In the same Windows WARP test, scrolling the editor with the mouse wheel used about 12% more CPU.

## 0.11.0 — 2026-12-13
여러 테이블의 DDL과 데이터를 한 번에 내보내고, 단일 테이블 내보내기와 대용량 조회·편집기 성능까지 함께 다듬었어요.

### 새로 생긴 것
- 사이드바에서 첫 테이블을 고른 뒤 Shift를 누르고 마지막 테이블을 클릭하면 그 사이의 테이블이 모두 선택돼요. 따로 떨어진 테이블은 Mac에서 Cmd, Windows에서 Ctrl을 누르고 클릭해 하나씩 고를 수 있어요.
- 예를 들어 테이블 4개를 선택하고 마우스 오른쪽 단추를 눌러 보세요. 테이블을 만드는 SQL만 필요하면 [선택한 테이블 4개의 DDL 내보내기…]를, 데이터도 필요하면 [선택한 테이블 4개의 DDL과 데이터 통합 내보내기…]를 고르세요. PostgreSQL, MySQL, Oracle, SQL Server에서 외래 키 관계를 살펴 부모 테이블을 먼저 만들도록 순서를 정해요.
- [단일 SQL 파일]을 고르면 한 파일에 모아 저장해요. [폴더에 테이블별 파일 저장]을 고르면 데이터는 CSV, TSV, JSON, SQL (INSERT 문), XLSX (Excel) 형식으로 나눠 저장할 수 있어요.

![여러 테이블 내보내기 창에서 테이블 4개를 선택하고 DDL과 데이터를 함께 내보내도록 설정한 화면](assets/v0110-multi-export.webp)

- 테이블 하나를 마우스 오른쪽 단추로 클릭하고 [데이터 내보내기…]를 고르면 필요한 열과 행만 골라 저장할 수 있어요. WHERE 조건식, 정렬 기준 (ORDER BY), 최대 행 수 (LIMIT)를 정하고 형식과 인코딩을 바꿔 보세요. CSV 등은 디스크에 파일을 쓰지 않고도 처음 10행까지 미리 볼 수 있어요.

![orders 테이블에서 결제가 끝난 주문을 금액이 큰 순서로 정렬하고 CSV로 미리 보는 화면](assets/v0110-export.webp)

- 데이터나 DDL을 내보낼 때는 임시 파일에 다 쓴 뒤에만 기존 파일을 교체해요. 도중에 취소하거나 연결이 끊겨도 기존 파일이 남아요. 다시 쓸 수 없는 작업용 보조 세션은 폐기하고 기본 조회 연결은 그대로 유지해요.
- GitHub 업데이트 노트와 소개 페이지의 안내 그림이 밝은 테마와 어두운 테마에 맞춰 바뀌어요. 테마를 구분할 수 없는 환경에서는 이번 업데이트 노트의 두 그림이 어두운 테마로 보여요.

### 좋아진 것
- Oracle 10만 행 CSV 내보내기: 49.8~53.8초 → 27.2~30.0초
- PostgreSQL 1만 열 메타데이터 조회: 2.46초 → 0.20초
- Windows VDI(WARP) 200KB SQL 입력 CPU: 24.9% → 23.3%
- Windows VDI(WARP) 40줄 SQL 입력 CPU: 25.1% → 22.6%
- Oracle은 11g와 19c에서 측정했어요. Windows 가상 데스크톱(VDI)의 CPU 사용량은 소프트웨어 그리기(WARP)를 켜고 화면 배율 100%에서 6번씩 측정한 중앙값이에요.
- 20만 행에 이르는 대용량 조회 결과를 여러 행씩 묶어 처리해요. 결과 표에 긴 글(CLOB)을 표시하거나 복사할 때 메모리를 덜 쓰고, 자동완성 후보를 찾거나 사이드바의 테이블 목록을 그릴 때 중복 작업을 줄였어요.
- 결과가 보관 상한을 넘으면 다시 실행해도 안전한 조회에서 [전체 행 스트리밍 내보내기…]로 모든 행을 파일에 바로 쓸 수 있어요. 원래 SQL을 서버에서 다시 실행하므로 결과 표에서 적용한 필터와 정렬은 반영되지 않아요.
- 스키마의 DDL을 읽기 쉽게 정리하고, 저장이 끝날 때까지 기존 파일을 보호해요.

### 고친 것
- PostgreSQL에서 파티션이나 상속 관계가 있는 테이블의 행이 중복되지 않도록 고쳤어요. 복원할 때 시퀀스의 다음 번호와 생성 열도 올바르게 처리해요.
- MySQL에서 시간대가 `+09:00`인 연결로 내보낸 `TIMESTAMP` 값이 복원 후에도 같은 시각을 가리켜요. 자동 증가 키의 `0` 값과 숨은 열의 데이터도 보존해요.
- Oracle 11g에서는 가상 열을, 19c에서는 `INVISIBLE` 열을 올바르게 복원해요. `US7ASCII` 서버에 `CP949`로 연결해 내보낸 한글은 복원 후에도 원래 바이트를 유지해요.
- SQL Server에서 `IDENTITY` 값을 유지하고 계산 열과 `ROWVERSION`은 서버에서 다시 만들도록 했어요. 외부 도구용 스크립트에서는 `GO`로 실행할 묶음을 나눠요.
- 원격 Oracle 19c에서 연달아 내보낼 때 `DBMS_METADATA` 설정을 바꾸거나 되돌리는 응답이 잠시 늦어지면 작업이 중단되던 문제를 고쳤어요.
- 소수점 뒤에 키워드가 오거나 점(`.`) 뒤에 공백이나 주석이 있어도 SQL 문장을 올바르게 나눠요. 중첩 블록과 트랜잭션의 경계, PostgreSQL의 달러 인용 구문도 더 정확하게 구분해요.
- 커밋 도중 연결이 끊겨 결과를 알 수 없을 때 같은 변경을 다시 커밋하지 않도록 보호해요. 이미 종료된 세션은 연결 풀에서 다시 빌려주지 않아요.

### 알아 둘 점
- 여러 테이블을 단일 SQL 파일로 내보내거나 폴더에 테이블별 SQL INSERT 파일로 저장할 때는 복원 호환성을 위해 UTF-8 인코딩을 사용해요.
- Oracle 11g에서 별도 시퀀스와 트리거로 번호를 매긴다면 이 두 객체의 DDL도 따로 내보내 주세요.

## 0.10.0 — 2026-12-12
Windows 원격·가상 데스크톱(VDI)에서 CPU 사용량을 한 번 더 크게 줄였고, 대용량 결과 정렬·Oracle 데이터 가져오기·여러 창 동시 저장 보호까지 함께 강화했어요.

### 새로 생긴 것
- 2만 행이 넘는 결과 표에서는 정렬·검색·필터 적용을 배경에서 처리해요. 계산하는 동안에도 표를 볼 수 있고, 표 아래 ‘정렬 중…’ 옆의 [취소]를 누르거나 조건을 바꿀 수 있어요. 셀을 고치는 중에 정렬이 끝나도 처음 편집을 시작한 행에 변경 내용이 반영돼요.

![연결 목록과 SQL 편집기 아래에 조회 결과가 표로 보이는 화면](assets/preview-light.webp)

- 여러 Tessera 창에서 서로 다른 연결의 설정이나 비밀번호를 동시에 저장해도 서로 덮어쓰지 않아요. 연결 목록과 비밀번호 금고는 파일을 잠근 뒤 새 내용을 임시 파일에 적어 안전하게 교체해요. 저장 작업은 전용 대기열에서 처리해 저장 중에도 화면을 계속 사용할 수 있어요.

### 좋아진 것
- Windows 원격·가상 데스크톱(VDI)에서 소프트웨어 그리기(WARP)를 쓸 때 단색 영역을 더 빠르게 그리고, 윤곽선을 부드럽게 다듬는 작업은 필요한 영역에만 적용해요. 화면 배율 100%로 측정했을 때 앱 CPU 사용량이 글자 입력 시 33~36%, 결과 표 휠 스크롤 시 약 52% 줄었어요. 실행 시간 표시를 제외한 화면은 화소 단위로 같았어요.
- 표준(thin) 드라이버로 UTF-8(AL32UTF8) Oracle 서버에 데이터를 가져올 때 배열로 여러 행을 한꺼번에 넣어요. 10만 행을 가져오는 데 Oracle 11g XE에서 44.7초가 걸렸어요. 기존 방식을 쓴 Oracle 19c(US7ASCII)의 104.3초와 비교하면 약 2.3배 빠른 결과예요. 배열 삽입을 지원하지 않는 열이나 문자셋에는 자동으로 기존 방식을 써요. 오류 행 처리에서 [건너뛰고 거부 파일에 적기]를 고르면 실패한 묶음은 한 행씩 다시 시도해요.
- SSH 터널로 연결한 PostgreSQL에서 긴 조회를 취소할 때 쓸 보조 연결을 미리 준비해요. 시험 20회 중 19회는 0.1초 안에 취소 응답을 받았고, 20회 모두 같은 세션에서 다시 조회할 수 있었어요.
- Oracle 클라이언트(Thick) 연결에서도 서버에서 행을 가져올 때부터 보관할 행 수에 상한을 적용해 불필요한 전송을 줄였어요.

### 고친 것
- Oracle 시간대 열에 날짜와 시각을 가져올 때 세션 시간대가 중복 적용돼 한국 시간 기준으로 9시간 일찍 저장되던 문제를 고쳤어요. `TIMESTAMP WITH TIME ZONE`은 원본 시각과 오프셋을 보존하고, `TIMESTAMP WITH LOCAL TIME ZONE`은 같은 시점을 세션 시간대에 맞춰 보여 줘요.

### 알아 둘 점
- 연결 목록과 비밀번호 금고의 동시 저장 보호는 `0.10.0`부터 적용돼요. `0.9.17` 이하 버전은 새 잠금 규칙을 따르지 않아요. 같은 데이터 폴더를 여러 창에서 사용한다면 모든 창을 `0.10.0`으로 업데이트한 뒤 저장해 주세요.

## 0.9.17 — 2026-12-12
조회 결과가 많아도 첫 화면을 먼저 볼 수 있고, 결과 표에서 검색하거나 데이터를 내보낼 때 기다리는 시간이 줄었어요.

### 새로 생긴 것
- 조회가 끝날 때까지 기다리지 않아도 먼저 받은 행부터 보여 드려요. 결과는 기본 20만 행까지 보관해요. 더 필요하면 다시 실행해도 안전한 조회에서 [처음부터 다시 실행해 모두 받기]를 한 번 눌러 전체를 받을 수 있어요. 설정 › 편집기·실행 › 결과에서 화면에 표시할 행 수와 보관할 행 수를 따로 정할 수 있어요.

![연결 목록과 SQL 편집기 아래에 조회 결과가 표로 보이는 화면](assets/preview-light.webp)

- 결과 표에서 바로 고칠 수 있는 항목을 더 정확하게 가려내요. 집계나 조인 결과, 계산식으로 만든 값처럼 직접 바꾸면 안 되는 항목은 미리 편집을 막아요.

![결과 표에서 바꾼 셀과 지울 행을 표시하고 변경 내용을 검토하는 화면](assets/preview-edit-light.webp)

- 설정 › 진단이나 정보 창의 업데이트 칸에서 [자세히 보기]를 누르거나, 정보 창에서 [웹에서 그림과 함께 보기]를 누르면 브라우저에서 해당 버전의 GitHub 업데이트 노트가 열려요. 폐쇄망이나 오프라인에서도 앱 안의 글을 읽을 수 있고, 앱이 그림을 받으려고 외부에 접속하지 않아요.

### 좋아진 것
- Oracle 10만 행 조회: 11.6초 → 5.3초
- 대용량 조회 후 다음 질의(PostgreSQL): 1.5초 → 즉시
- 10만 행이 담긴 결과 표에서 검색은 약 3배, INSERT 문으로 내보내기는 약 5배 빨라졌어요.
- 긴 SQL을 입력할 때 글자가 더 부드럽게 따라와요.
- Windows 원격·가상 데스크톱에서 글자를 입력할 때 앱의 CPU 사용량이 약 38% 줄었어요.
- 글자와 배경의 대비를 높이고 화면 배율에 맞춰 간격을 다듬어 표와 안내 문구를 읽기 편해졌어요.

### 고친 것
- Oracle 자동 연결에 실패하면 실제로 사용할 수 있는 설치 방법과 설정 위치를 안내하도록 바로잡았어요.
- 결과 표를 열어 둔 채 글자 배율을 바꿀 때 행 번호 칸의 너비도 함께 바뀌도록 고쳤어요.
- 찾은 글자를 둘러싼 테두리가 첫 글자의 획에 닿던 문제와 앱 안의 업데이트 노트에서 이전 버전의 소제목 일부가 빠지던 문제를 고쳤어요.
- 대용량 조회를 멈추거나 결과를 일부만 받았을 때 상태줄과 복사·내보내기 안내에 받은 행 수와 결과가 잘렸는지를 일관되게 표시해요.

### 알아 둘 점
- 결과가 보관 상한(기본 20만 행)을 넘으면 화면에 안내가 나와요. 설정 › 편집기·실행 › 결과에서 [메모리에 둘 최대 행]을 바꾸거나, 제한 없이 모두 받으려면 `0`으로 설정하세요.
- Windows 원격·가상 데스크톱에서 CPU 사용량을 더 줄이는 작업은 다음 버전에서도 이어 갈게요.

## 0.9.16 — 2026-12-11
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

## 0.9.15 — 2026-12-07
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

## 0.9.14 — 2026-12-07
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

## 0.9.13 — 2026-12-06
### 고친 점
- **Windows: GPU 없이 화면을 그리는 환경에서 글자를 칠 때 앱 쪽 부하와 버벅임을 줄였습니다.**
  - 글자마다 창 전체를 다시 그리던 방식에서 바뀐 부분만 다시 그리고 그 영역만 화면에 갱신하도록 바꿨습니다. 소프트웨어 그래픽 장치(GPU 없음)나 원격 세션(가상 데스크톱·원격 데스크톱 등)에서 자동으로 적용됩니다.
  - 시험 PC에서 소프트웨어 그리기로 잰 값: 키를 누르고 화면에 나오기까지 66ms → 34ms(중간값), 글자를 칠 때 앱 CPU 296% → 20%(1코어=100% 합산 기준, 후속 수정 뒤 재측정 22%), 입력 없이 대기할 때 72% → 2%.
  - 대기 중 화면 갱신 요청이 초당 60회에서 4회로 줄었습니다.
  - 실제 원격 데스크톱·가상 데스크톱(Horizon 등)의 화면 전송 체감은 아직 측정하지 않았습니다.
- **아주 긴 SQL(200KB) 끝에서 글자를 칠 때 화면이 멈추던 문제를 고쳤습니다.** 예전에는 Windows에서 치는 동안 화면이 갱신되지 않았고, 맥에서도 벤치마크 기준 글자 하나에 75ms가 걸렸습니다(지금은 12ms, 중간값).
- **글자를 칠 때 편집기 밖 영역(사이드바·탭 줄·결과)을 다시 그리지 않습니다.**
- **진단 로그에 화면 장치와 그리기 수치가 기록됩니다.** 원격·VDI 환경에서 버벅임이 남는지 원인을 파악하는 데 쓰입니다. 화면 진단 수치에는 SQL·비밀번호·DB 사용자 이름이 들어가지 않습니다(내보내기 방법은 아래 '알아 둘 점' 참고).
- **자동 완성: Enter를 누르면 화면에 표시된 상태 그대로 동작합니다.**
  - Enter로 입력되는 항목만 배경을 진하게 채웁니다. Enter가 줄바꿈으로 동작하는 상태면 테두리만 표시하고 아래에 `'Tab: 넣기 · Enter: 줄바꿈 · ↓로 고르면 Enter도 넣기'`를 안내합니다. Tab은 언제나 항목을 입력합니다.
  - 대소문자만 다른 이름(`emp` → `EMP`)은 Enter로 입력합니다.
  - 한글 마지막 글자를 친 직후나 빠르게 치다 목록이 바뀌기 전에 Enter를 눌러도, 그때 화면에 표시돼 있던 상태 그대로 동작합니다(진하게 선택돼 있었으면 입력, 테두리 상태나 Esc로 닫은 직후면 줄바꿈. 예전에는 늘 줄바꿈이 됐습니다).
  - 마우스를 올린 항목과 키보드로 고른 항목의 색을 나눴고, 앱 안의 모든 메뉴에 똑같이 적용했습니다.
- **다크 모드에서 선택한 항목이 잘 보이게 했습니다.** 자동 완성 목록 테두리, 사이드바에서 선택한 개체, 결과 하위 탭, 초점 테두리, 텍스트 선택 색을 더 또렷하게 했습니다.
- **PostgreSQL: 커밋하지 않은 변경이 있는 탭(수동 커밋 탭 및 `BEGIN`으로 연 트랜잭션)에서 [중지]를 누르면 먼저 묻습니다.** PostgreSQL은 문장 하나가 취소되면 그 트랜잭션 전체를 더 쓸 수 없어, 남은 변경은 롤백만 할 수 있습니다(이전 판에서도 같았습니다).
- **Oracle(thin): 네트워크가 기본 취소 신호(TCP OOB)를 전달하지 못하는 환경에서도 보조 취소 신호를 한 번 더 보내, [중지]가 연결을 끊지 않고 멈추도록 개선했습니다(19c 포트 전달 환경에서 확인).** 다만 11.2 등 서버 취소가 듣지 않는 경우에는 여전히 연결을 끊을 수 있어, Oracle thin 연결에서 커밋하지 않은 변경이 있으면 19c를 포함해 [중지] 전에 먼저 묻습니다.
- **네트워크가 잠깐 멈춘 사이 [중지]를 눌렀을 때 최대 12초까지 기다리던 일을 줄였습니다.** 강제 중지 단계에서 1.5초마다 중지 요청을 다시 시도합니다(단위 시험으로 확인).
- **Ctrl+T(⌘T)를 빠르게 두 번 누르면 탭이 두 개 열립니다.** 예전에는 두 번째 입력을 버렸습니다.
- **세션을 되살린 뒤 새 탭 이름이 되살린 탭과 겹치던 문제를 고쳤습니다.** 언어를 바꾼 뒤 세션을 되살려도 겹치지 않습니다.
- **화면 곳곳에서 '중단'과 '중지'로 섞여 쓰이던 표기를 '중지' 하나로 통일했습니다.** [중지] 확인 창에는 현재 탭의 연결 종류만 표시합니다.
- **Windows: 실행 파일에 버전 정보가 들어갑니다.** 탐색기 속성 › 자세히에서 파일 버전·제품 버전을 볼 수 있습니다.
- **Windows: 제거할 때 '설정과 저장된 비밀번호도 지우기'를 선택할 수 있습니다.** 기본값은 예전처럼 남깁니다(다시 설치하면 그대로 쓰입니다). 앱 업데이트 과정에는 이 선택 항목이 나오지 않습니다.

### 알아 둘 점
- **VDI·원격 환경 진단 로그 보내기:** 0.9.13에서 평소처럼 **1~2분 정도 글자를 친 뒤**(30초마다 그리기 수치가 한 줄씩 기록됩니다) 상단 메뉴 **[파일] › [진단 로그 내보내기…]**(또는 설정 › 진단 › 로그 묶음 내보내기)를 누르세요. 다운로드 폴더에 `tessera-logs-날짜-시각.zip` 파일이 만들어지고 탐색기·Finder가 그 위치를 열어 줍니다. 이 zip 파일을 담당자나 GitHub 이슈로 보내 주시면 됩니다(버벅임이 남아 있다면 느렸던 시각도 함께 적어 주세요). 로그 묶음은 텍스트 파일이라 보내기 전에 직접 내용을 확인하실 수 있습니다.
- **Windows 부분 그리기 끄기:** 원격·가상 데스크톱에서 화면 잔상 등 그리기 이상이 보이면 환경 변수 `TESSERA_PRESENT_DIRTY=0`을 설정한 뒤 Tessera를 다시 실행하면 예전 그리기 방식으로 돌아갑니다.
- **Windows 제거 시 '설정과 저장된 비밀번호도 지우기':** 이 항목을 선택하고 제거하면 `%APPDATA%\app.tessera.desktop` 폴더(연결 설정·비밀번호 금고·저장된 세션·스니펫 등)와 Windows 자격 증명 관리자의 `.Tessera` 항목이 영구 삭제되어 복구할 수 없습니다. 회사 PC·VDI에서 보안 정책으로 PowerShell 실행이 막혀 있으면 비밀번호 삭제 여부를 확인하지 못할 수 있으며, 이때 뜨는 안내에 따라 **Windows 자격 증명 관리자 › Windows 자격 증명 › 일반 자격 증명**에서 이름이 `.Tessera`로 끝나는 항목을 직접 지워 주세요.

## 0.9.12 — 2026-11-28
### 고친 점
- **맨 앞에 한 줄 주석(`-- …`)이 있는 Oracle 문장이 실패하던 것을 고쳤습니다.** 주석이 영문이든 한글이든 `ORA-00900`으로 끝나던 일입니다(0.9.11 포함 이전 판에도 있었음).
- **실행 중인 질의가 있는 탭을 닫거나, 연결을 끊거나, 앱을 끌 때 먼저 묻습니다.** 확인하면 질의를 멈춥니다 — 서버가 취소를 받지 않으면 연결을 끊어 멈춥니다. 자동 커밋 탭에서 취소된 문장의 변경은 남지 않고, 수동 커밋 탭은 세션이 닫힐 때 서버가 되돌립니다.
- **SQL Server·Oracle에서 [중지]가 연결을 끊어야 할 때, 커밋하지 않은 변경이 있으면 먼저 묻습니다.** 끊으면 그 변경은 서버에서 사라집니다. 이렇게 끊은 뒤에는 '중지하려고 연결을 끊었습니다'로 알려 망 끊김과 가릅니다.
- **연결 창의 'keep-alive 주기 (초)'가 이제 실제로 적용됩니다.** 예전에는 저장만 되고 연결에 쓰이지 않았습니다.
- **화면에 있지만 쓰이지 않던 설정을 정리했습니다.** MySQL 연결 문자셋은 고르는 칸 대신 실제로 쓰는 utf8mb4를 보입니다. '기본 최대 행'은 표시 상한이라고 바르게 적었습니다. '단축키 표시'를 끄면 Windows 메뉴 막대의 단축키도 숨깁니다.
- **탭을 닫은 뒤 바로 누른 단축키(⌘T·Ctrl+T 등)가 먹지 않던 것을 고쳤습니다.** 닫은 뒤 남은 편집기로 초점이 돌아갑니다(0.9.11에도 있었음).

## 0.9.11 — 2026-11-27
### 고친 점
- **앱이 사용자가 실행하지 않은 변경 문장을 DB에 보내지 않게 했습니다.**
  - Oracle: 연결할 때 실행 계획을 미리 만들고 지우던 일(`EXPLAIN PLAN`·`DELETE FROM PLAN_TABLE`)을 없앴습니다. 연결 직후 업무 표를 골라 읽던 일도 없앴고, 사전 뷰만 읽습니다.
  - Oracle: [추정 계획](⌘E)이 남긴 계획 행은 `DELETE` 문장 대신 되돌리기로 치웁니다. 수동 탭의 커밋하지 않은 작업은 그대로 둡니다.
  - PostgreSQL: 수동 커밋 탭에서 앱이 내부로 읽는 조회(편집 준비·키 판별)가 먼저 트랜잭션을 열지 않습니다.
  - 이제 앱이 스스로 보내는 문장은 조회와 세션 설정뿐입니다(PostgreSQL·MySQL·SQL Server·Oracle).
- **Windows: 앱을 한 번 실행했는데 창이 두 개 뜨던 문제를 고쳤습니다.** 같은 사용자 세션에서는 앱이 하나만 뜹니다.
- **Windows: 콘솔 창이 함께 뜨지 않고, 작업 표시줄·바로 가기에 앱 아이콘이 보입니다.**
- **Windows: 글자를 칠 때 버벅이던 문제를 줄였습니다.** 최근 파일 목록을 칠 때마다 디스크에서 읽지 않습니다.
- **의존 부품을 보안 판으로 올렸습니다.** 동작·화면은 바뀌지 않습니다.

## 0.9.10 — 2026-11-19
### 고친 점
- **인증서 검증 부품을 보안 판으로 올렸습니다.** 신뢰가 철회된 인증서 경로를 이제 거부합니다.
  - 해당: CA 인증서 파일을 따로 지정하지 않고 TLS(인증서 확인)로 붙는 DB 연결과, 클라우드 로그인 요청입니다.
  - 동작·화면은 바뀌지 않습니다. 정상 인증서를 쓰는 서버에는 그대로 붙습니다.

## 0.9.9 — 2026-11-16
### 고친 점
- **커밋 방식을 바꾸거나 커밋·롤백을 누른 직후 실행한 문장이, 화면에 보인 것과 다르게 확정되거나 되돌려지던 문제를 고쳤습니다.** 0.9.8 이전 판에 모두 있던 문제입니다. 연결이 바쁘거나 서버가 멀어 그 작업이 늦게 끝날 때 일어났습니다.
  - **[수동]을 누른 직후 실행한 경우:** 수동으로 바뀌기 전에 실행되어 서버에는 이미 커밋됐는데, 화면에는 '수동 · 대기 1'·'미커밋 1'로 보였습니다. 그 뒤 [롤백]을 눌러도 되돌아가지 않았습니다.
  - **[자동 커밋]을 누른 직후(확인창에서 [커밋 후 계속]·[롤백 후 계속]을 고른 경우 포함) 실행한 경우:** 실행은 성공('1행이 영향을 받았습니다')으로 보였지만, 자동 커밋으로 바뀌는 과정의 롤백에 함께 쓸려 **조용히 되돌려졌습니다**. 수동 탭에서 실행이 아직 도는 동안 [자동 커밋]을 눌러도 같았습니다.
  - **[커밋]·[롤백]을 누른 직후 실행한 경우:** 그 실행은 새 트랜잭션에 들어갔는데 미커밋 수가 0으로 보일 수 있었습니다. 그 상태로 [자동 커밋]을 누르거나 탭을 닫으면 묻지 않고 되돌렸습니다.
  - **이제는:** 커밋 방식 바꾸기·커밋·롤백이 끝날 때까지 그 탭의 실행이 기다립니다. 실행 줄에 '수동 전환 중… 끝나면 실행합니다' 같은 안내가 보이고, 끝난 뒤의 방식으로 보냅니다. 기다리는 동안 [취소](⌘.)를 누르면 서버에 아무것도 보내지 않습니다. 앞 작업이 실패하면 실행하지 않고 그 이유를 보여 줍니다. 수동 탭에서 실행이 도는 동안에는 [자동 커밋]·[커밋]·[롤백]을 받지 않고 "실행 중입니다 — 실행이 끝난 뒤 다시 누르세요"를 보여 줍니다. 미커밋 수는 문장을 보낸 때의 방식으로 셉니다.
  - **확인해 주세요:** 수동 탭에서 [자동 커밋]을 누르고(확인창에서 [커밋 후 계속]을 고른 경우 포함) 곧바로(또는 실행이 도는 중에) INSERT·UPDATE·DELETE를 실행한 적이 있다면, 그 표를 다시 조회해 변경이 서버에 남아 있는지 확인해 주세요. 남아 있지 않다면 그 문장을 다시 실행해야 합니다. 반대로 [수동]을 누르고 곧바로 실행한 변경을 롤백했다면, 그 변경이 실제로는 서버에 남아 있을 수 있습니다.

## 0.9.8 — 2026-11-15
### 고친 점
- **결과 표에서 고친 값을 커밋할 때, 같은 탭에서 그사이 스키마를 바꿨다면 다른 스키마에 있는 같은 이름 표의 행이 바뀌던 문제를 고쳤습니다.** 0.9.4부터 있던 문제입니다.
  - 일어나는 조건: 기본 키(또는 고유 키)가 있는 표를 스키마 이름 없이 조회한 뒤(`SELECT … FROM 표`), 같은 탭에서 현재 스키마를 바꾸고(Oracle `ALTER SESSION SET CURRENT_SCHEMA`, PostgreSQL `SET search_path`, MySQL·SQL Server `USE`), [결과 고정]으로 남겨 둔 그 결과를 고치거나 그 결과에 보내지 않은 채 남아 있던 편집을 커밋한 경우입니다.
  - 영향: 처음 조회한 표가 아니라, 바꾼 스키마에 있는 같은 이름 표에서 키 값이 같은 행이 바뀌었습니다. 이렇게 고친 적이 있다면 두 스키마의 그 표를 조회해 값이 맞는지 확인해 주세요.
  - 이제 결과마다 그 결과를 낸 때의 연결과 현재 스키마를 기억합니다. 커밋할 때 현재 스키마가 바뀌었거나 다시 연결했거나 연결이 없으면 보내지 않고, 검토 창에 이유와 "그 SELECT를 다시 실행한 뒤 고치세요"를 보여 줍니다. 고친 내용은 지워지지 않고 남습니다(버리려면 결과 아래 [전체 취소]).
  - 다시 연결했더라도 스키마를 바꾼 적이 없고 같은 사용자로 접속했다면 그대로 커밋할 수 있습니다(끊긴 동안 남겨 둔 편집을 다시 연결한 뒤 저장하는 경우).

## 0.9.7 — 2026-11-15
### 새로 된 것
- **여러 문장을 한꺼번에 실행한 결과에서도 기본 키가 없는 Oracle 표를 [편집용으로 다시 조회]로 편집할 수 있습니다.** 예전에는 여러 문장 실행의 결과는 늘 편집할 수 없었습니다.
  - 누르면 그 결과 하나만 그 자리에서 다시 조회합니다. 같은 실행의 다른 결과 탭과 메시지는 그대로 남고, 앞에 실행한 INSERT·UPDATE 같은 문장은 다시 실행하지 않습니다.
  - 다시 보내는 것은 그 결과를 낸 SELECT와 그때의 바인드 값 그대로입니다(실행 뒤 편집기 글을 바꿔도 상관없습니다). 탭이 쓰던 같은 세션에서 보냅니다.
  - 실행한 뒤 연결을 다시 맺었거나 현재 스키마가 바뀌었으면 단추 대신 "그 SELECT를 다시 실행하세요" 안내를 보여 줍니다.
- 다시 조회하는 동안 그 결과 위에 "다시 조회하는 중… ⌘.로 중단"과 [중단] 단추가 보입니다. 멈추거나 오류가 나면 결과는 그대로 남습니다.

### 바뀐 점
- **[수동] 커밋 탭에서는 [편집용으로 다시 조회] 단추 대신 편집할 수 없는 이유와 "자동 커밋으로 바꾸면 [편집용으로 다시 조회]가 나옵니다"를 보여 줍니다.** 수동 커밋 탭은 원래 결과를 편집할 수 없어서, 눌러도 편집이 켜지지 않는 단추였습니다. 자동 커밋으로 바꾸면 다시 실행하지 않아도 단추가 나옵니다.
- 연결이 끊기면 결과 탭을 보고 있을 때도 결과 위에 "연결이 끊겼습니다" 안내와 [다시 연결]이 보입니다. 아래 상태줄에도 '연결 끊김'이 표시됩니다. 끊긴 동안에는 [편집용으로 다시 조회]를 누를 수 없습니다.
- 연결 끊김·시간 초과 오류 알림을 영어 원문 대신 우리말로 보여 줍니다.
- 고친 칸 표시가 왼쪽 막대에서 칸 오른쪽 위 모서리의 작은 삼각형으로 바뀌었습니다(편집기 커서와 헷갈리지 않게).

### 고친 점
- 결과 탭 줄에 안내 글이 길게 붙으면 '결과 2'·'메시지' 탭이 한 글자 폭으로 눌려 보이던 문제를 고쳤습니다. 이제 탭은 제 폭을 지키고 안내 글이 줄임표로 잘립니다(전체 글은 마우스를 올리면 보입니다).

## 0.9.6 — 2026-11-15
### 고친 점
- **고정한 결과에서 [편집용으로 다시 조회]를 누르면, 그 결과의 조회가 아니라 같은 탭에서 마지막에 실행한 문장이 확인 없이 한 번 더 실행되던 문제를 고쳤습니다.** 0.9.5에서 생긴 문제입니다.
  - 일어나는 조건: 기본 키가 없는 Oracle 표의 조회 결과를 [결과 고정]으로 남겨 둔 뒤, 같은 탭에서 다른 문장 하나(INSERT·UPDATE·DELETE·프로시저 호출 등)를 실행하고, 고정해 둔 결과의 [편집용으로 다시 조회]를 누른 경우입니다. 여러 문장을 한꺼번에 실행했다면 일어나지 않았습니다.
  - 영향: 그 마지막 문장이 한 번 더 실행되었습니다(예: INSERT면 같은 행이 한 줄 더 들어감). 운영 연결의 "변경 문장을 실행합니다" 확인창도 뜨지 않았습니다. 자동 커밋이면 바로 저장되었고, [수동]이면 커밋하기 전까지는 되돌릴 수 있었습니다. 0.9.5에서 이렇게 눌렀다면 그 표에 같은 행이 겹쳐 들어가지 않았는지 확인해 주세요.
  - 이제 이 단추는 누른 결과 자신의 조회만 다시 보냅니다(고정한 결과도 자기 조회로 바르게 다시 조회됩니다). 그 조회가 읽기 문장이 아니면 단추 대신 안내를 보여 줍니다.
- 앱이 사용자 실행 없이 스스로 다시 보내는 조회(편집 준비가 늦게 끝났을 때의 다시 가져오기, 결과 편집을 저장한 뒤의 새로고침)도 읽기 문장일 때만 보냅니다. `SELECT … FOR UPDATE`처럼 행을 잠그는 조회는 다시 보내지 않고 알려 드립니다.

## 0.9.5 — 2026-11-15
### 고친 점
- **기본 키가 없는 Oracle 표를 결과에서 고칠 때, 조회한 행이 아닌 다른 행이 바뀔 수 있던 문제를 고쳤습니다.** 이런 표는 행의 자리(ROWID)로 행을 찾는데, 조회한 뒤 다른 사용자가 그 행을 지우고 새 행을 넣으면 새 행이 같은 자리를 받을 수 있었습니다. 0.8.0부터 있던 문제입니다. 이제 이렇게 바뀝니다.
  - 키 없는 표의 조회는 쓴 문장 그대로 보내고 결과를 **읽기 전용**으로 엽니다(조회 방식·서버 부담은 예전과 같습니다). 고치려면 결과 위 안내 줄의 **[편집용으로 다시 조회]**를 누르세요. 그때만 행 자리와 행 변경 표식(ORA_ROWSCN)을 함께 읽어 옵니다.
  - 고칠 때는 자리와 변경 표식이 모두 맞아야 저장합니다. 맞지 않으면 아무것도 저장하지 않고 "조회 뒤 이 행(또는 같은 블록의 다른 행)이 바뀌었습니다 — 다시 조회한 뒤 고치세요"라고 알려 드립니다. 다른 세션이 같은 블록(저장 단위)의 다른 행만 바꿔도 다시 조회를 요구합니다(데이터는 바뀌지 않습니다).
  - 그래서 0.9.4에서 키 없는 표를 조회하면 바로 고칠 수 있던 것이, 이번 판부터는 한 번 더 누르는 단계가 생깁니다. 결과에 ROWID 열을 직접 넣어 조회해도 같습니다.
- US7ASCII 데이터베이스에 문자셋을 정하지 않고 붙은 연결에서, 보낼 수 없는 문장(한글 리터럴 등)을 실행하면 몇 초 기다린 뒤에 막히던 것을 바로 막도록 고쳤습니다. 서버에는 아무 질의도 가지 않습니다.
- 타자를 치는 동안 자동 완성이 데이터베이스 연결을 모두 쓰는 바람에 실행이 몇 초 늦게 시작되던 것을 고쳤습니다. 자동 완성은 이제 연결 하나만 차례로 쓰고, 사용자 실행이 먼저입니다(자동 완성 목록이 조금 늦게 뜰 수 있습니다).

## 0.9.4 — 2026-11-14
### 고친 점
- **자동 커밋 탭에서 스키마·데이터베이스를 바꾼 뒤의 실행이 다른 스키마의 같은 이름 표를 바꿀 수 있던 문제를 고쳤습니다.** Oracle `ALTER SESSION SET CURRENT_SCHEMA`, MySQL·SQL Server `USE`, PostgreSQL `SET search_path` 같은 세션 설정은 그 문장이 돈 세션에만 남는데, 그 탭의 다음 실행이나 결과 편집 커밋이 다른 세션에서 돌면(다른 탭 실행·스키마 트리·자동 완성 등이 그 세션을 쓰던 순간) 로그인 스키마의 같은 이름 표가 바뀌었습니다. 0.8.0부터 있던 문제입니다(PostgreSQL·SQL Server·Oracle에서 확인, MySQL은 같은 길로 봄 — 같은 이름 표가 두 스키마에 있을 때만, 없으면 '표 없음' 오류로 끝났습니다). 이제 세션 설정을 실행한 탭은 자기 세션에서만 실행하고(상태줄 '세션 고정' — 세션 설정·PL/SQL 블록·프로시저 호출을 돌린 자동 커밋 탭은 그 탭 전용 연결을 하나 더 씁니다), 그 세션이 끊기면 다른 세션에서 돌리지 않고 실행을 막은 뒤 설정 문장을 다시 실행하라고 알립니다. 트랜잭션이 열린 탭에서는 세션 설정 문장을 받지 않습니다(커밋·롤백 뒤 다시). 이전 판에서 자동 커밋 탭으로 세션 설정(스키마 바꾸기) 뒤에 UPDATE·DELETE·결과 편집을 했다면, 로그인 스키마에 같은 이름 표가 있는지와 그 표의 값을 확인해 주세요.
- 서버가 막 켜진 Oracle에 붙은 직후, 배경 사전 조회(편집 준비·외래 키 정보)가 세션을 모두 차지해 새 탭의 조회가 최대 25초 기다리던 것을 고쳤습니다. 배경 조회는 세션 하나만 차례로 쓰고 사용자 실행이 먼저입니다.
- 같은 때 연결 끊김 알림이 연결 직후 준비 작업이 끝날 때까지 늦던 것을 고쳤습니다(Oracle 11.2 시험 서버에서 4~6초 → 바로. 19c 시험 서버에서는 연결 직후 스키마 트리를 불러오는 동안 3초쯤 남았습니다).
- `SELECT … FROM DUAL`처럼 편집할 수 없는 Oracle 사전 표 조회는 편집 준비 확인 없이 바로 실행합니다(서버가 막 켜진 직후 13~15초 기다리던 것).
- 키 없는 Oracle 표의 편집 준비 확인이 3초를 넘으면 결과를 먼저 보여 주고, 준비가 끝나면 같은 조회를 한 번 더 가져와 편집을 켭니다(예전에는 결과를 20초까지 붙잡았습니다). 다시 가져올 때는 정렬·거르기·선택·스크롤을 그대로 두고, 메시지 탭에 "편집을 켜려고 같은 조회를 한 번 더 가져왔습니다"를 남깁니다. 10초 넘게 걸린 조회는 다시 보내지 않습니다.
- 라이트 테마에서 [수동] 커밋 단추가 켜졌는지 잘 보이지 않던 것을 고쳤습니다(켜진 칸에 진한 테두리와 면).

## 0.9.3 — 2026-11-14
### 고친 점
- **키보드로 탭을 바꾼 뒤(⌃Tab·⌘⇧]·⌘⇧[·⌘1~9) 다음 단축키가 먹지 않던 문제를 고쳤습니다.** 바꾼 탭의 편집기에 바로 초점이 가서 ⌘↵ 실행·⌘⌥C 커밋 같은 단축키가 마우스로 누르지 않아도 됩니다.
- 문자셋을 정하지 않은 연결로 US7ASCII 데이터베이스에 붙으면 문자셋 선택 창이 뜹니다. 이 창이 떠 있을 때 ⌘↵(실행)를 누르면 그 키가 창의 답(권장 선택)으로 들어가 다시 연결되던 문제를 고쳤습니다. 이제 이 창은 Enter만 답으로 받습니다.
- 연결이 끊기면 같은 내용이 탭 위 띠·결과 자리 알림·빨간 오류·상태줄에 겹쳐 나오던 것을 결과 자리의 끊김 알림 한 곳으로 모았습니다. 다시 연결한 뒤에는 지난 연결 오류가 남지 않습니다. 오류 번호도 한 가지로 맞췄습니다.
- [수동] 커밋을 고른 탭의 연결이 끊긴 동안 도구모음·상태줄이 "자동 커밋"으로 보이던 것을 고쳤습니다(0.9.2에서도 다시 연결하면 수동 그대로였고, 끊긴 동안 실행은 수동 세션을 다시 연 뒤에만 됩니다). 이제 끊긴 동안에도 "수동"으로 보입니다.
- Oracle thick 연결이 끊겼을 때 알림의 오류 번호가 "ORA-00000"으로 나오던 것을 실제 번호(예: ORA-03113)로 고쳤습니다.
- Azure·Google Cloud·AWS 인증 도구로 로그인할 때, 도구가 띄운 다른 프로그램이 출력을 쥐고 있으면 토큰을 받고도 30초 동안 기다리다 실패하던 문제를 고쳤습니다.

## 0.9.2 — 2026-11-14
### 고친 점
- **수동 커밋 탭이 연결이 끊긴 뒤 말없이 자동 커밋으로 바뀔 수 있던 문제를 고쳤습니다.** 수동 세션이나 연결 전체가 끊겼다가 다시 붙어도 탭은 수동 그대로이고, 다음 실행 때 수동 세션을 다시 엽니다(다시 열 수 없으면 까닭을 알리고 실행하지 않습니다). 끊길 때 커밋하지 않은 변경이 있었다면 서버에서 되돌려졌다고 알려 드립니다.
- 다시 연결한 뒤 [자동 커밋]을 누르면 그대로 자동 커밋으로 바뀝니다(전에는 수동으로 되돌아갈 수 있었습니다).
- **Oracle: 서버가 막 다시 켜진 직후처럼 '편집할 수 있는 결과인지'를 묻는 답이 늦게 오면, 첫 조회 결과가 '편집 불가'로 남던 문제를 고쳤습니다.** 늦은 답이 오면 같은 조회를 다시 가져와 편집을 켭니다. 다만 처음 실행이 10초를 넘었거나 표시 상한까지 행을 가져온 무거운 조회는 다시 보내지 않고 '편집하려면 다시 실행하세요'라고만 알려 드립니다.
- 보내지 않은 표 편집이 남아 있는 탭을 다시 실행하면 먼저 물어봅니다([버리고 실행]/[취소]).
- 0.9의 비밀번호 금고 파일이 없어진 경우에도 0.8.20 때의 키체인 비밀번호로 서버에 접속을 시도하지 않습니다(계정 잠금 횟수가 늘지 않습니다). 무엇이 문제인지 알림으로 안내합니다.
- 글자를 친 직후 편집기 커서가 잠깐 보이지 않던 문제를 고쳤습니다.

## 0.9.1 — 2026-11-11
### 고친 점
- **맥: 앱을 켤 때 키체인 암호 창에 늦게(15초 넘게) 답하면, 지난번에 열어 둔 편집기 글이 사라질 수 있던 문제를 고쳤습니다.** 0.9.0에서는 답을 기다리다 빈 화면으로 시작한 뒤 그 빈 화면을 저장해 이전 글을 덮었습니다. 이제 답이 올 때까지 이전 글을 덮지 않고, 답이 오면 그대로 되살립니다.
- 앱이 갑자기 꺼진 뒤(강제 종료·정전 포함) 다시 켜면 마지막으로 자동 저장된 편집기 글을 되살리고 알림으로 알려 드립니다. 앱이 스스로 죽은 경우에는 무슨 일이 있었는지 기록 파일을 남깁니다(설정 › 진단 › 문제 보고 묶음에 포함 — 비밀번호·쿼리 내용은 넣지 않습니다).
- 자동 저장을 끈 상태에서 저장하지 않은 글이 있으면, 앱을 닫기 전에 물어봅니다.
- 실행 중에 DB 연결이 끊기면 화면이 멈추지 않고 알림 띠로 알려 드립니다. 커밋하지 않은 변경이 사라졌는지, 커밋이 됐는지 알 수 없는지를 구분해 적고, [다시 연결] 단추를 둡니다. 끊긴 문장을 알아서 다시 실행하지는 않습니다.
- 새 문장을 실행할 때, 아직 저장하지 않은 그리드 편집이 말없이 지워지던 문제를 고쳤습니다. 편집이 남아 있는 결과는 지우지 않습니다.
- 저장된 비밀번호 파일을 읽을 수 없을 때(파일 손상·키체인 거부 등) 빈 비밀번호나 예전 비밀번호로 서버에 접속을 시도하지 않습니다(계정 잠금 횟수가 늘지 않습니다). 무엇이 문제인지와 다음에 할 일을 알림으로 안내하고, 설정 › 진단에서 상태를 볼 수 있습니다.
- 수동 커밋 탭에서 결과 표를 고치려 할 때, 저장 단계에 가서야 오류(TESSERA-TX-6001)가 나던 것을 미리 이유와 함께 알려 주도록 바꿨습니다.
- 행 상세 폼을 연 채 정렬·거르기를 해도 폼이 보던 행을 그대로 따라갑니다.
- MySQL·SQL Server 오류에도 쉬운 설명이 붙습니다(전에는 설명이 준비돼 있어도 보이지 않았습니다). 권한이 없어 실패한 경우의 설명을 네 DB 모두에 더했습니다.
- Oracle 11.2처럼 사전 조회가 느린 서버에서, 표를 고쳐 커밋한 직후 그 결과가 '편집 불가'로 바뀌던 문제를 고쳤습니다(편집 가능 여부를 묻는 답을 같은 연결에서 60초 동안 기억합니다. DDL·여러 문장 실행 뒤에는 다시 묻습니다).
- ⌘T(Ctrl+T)로 연 새 탭이 바로 글자를 받습니다(결과 표에 초점이 있을 때는 친 글자가 어디에도 들어가지 않았습니다).
- 화면 낭독기가 알림 띠, 폴더 삭제 확인창, '찾는 연결 없음' 안내를 읽습니다.
### 새 기능
- **연결 목록**: 운영/검증/개발 구역을 접고 펼 수 있고, 연결을 폴더로 묶을 수 있습니다. 목록 위 찾기 칸으로 이름을 걸러 봅니다. 접힌 상태와 폴더는 다시 켜도 그대로입니다.
- **패널 크기 조절**: 사이드바·편집기·결과 사이 경계를 끌어 크기를 바꿉니다. 결과 패널은 ⌘J(Ctrl+J)로 접고, 실행하면 다시 펴집니다. 크기는 다시 켜도 그대로이고, 명령 팔레트의 '패널 크기 기본값으로'로 처음 상태로 돌립니다.
- **스니펫**: 자주 쓰는 SQL을 이름·약어와 함께 저장해 두고, 편집기에서 약어를 치고 Tab을 누르거나 자동완성·명령 팔레트에서 골라 넣습니다. `${1:이름}` 자리표시는 Tab으로 옮겨 다닙니다. 파일로 내보내기·가져오기가 되고, 0.8.20에서 쓰던 스니펫은 스니펫 창의 '0.8.20 스니펫 가져오기'로 옮겨 옵니다(원래 파일은 그대로 둡니다).
- 단축키: 다음/이전 탭(⌘⇧]·⌘⇧[, Ctrl+Tab), n번째 탭(⌘1~9), 커밋(⌘⌥C)·롤백(⌘⌥R — 둘 다 확인창을 거칩니다), 실행 취소(⌘.), 내보내기(⌘⌥E), 변경 검토(⌘⇧R, 검토 창에서 ⌘↵로 커밋).
- 연결이 없는 탭에서 실행하면 [연결하고 실행]을 물어봅니다. 탭을 모두 닫은 뒤 여는 새 탭은 마지막에 쓰던 연결을 이어받습니다. 탭 목록에 연결 이름이 함께 보이고, 실행을 기다리는 문장이 있으면 탭 머리에 '대기 n'이 보입니다.
- 새 판이 있으면 상태줄에 표시가 뜹니다.
### 알아 둘 점
- 맥: 업데이트 뒤 처음 켤 때 키체인 암호 창이 뜨면 맥 로그인 암호를 넣고 **[항상 허용]**을 누르세요. 0.9.0 안내에 "다음 업데이트부터 한 번만 뜬다"고 적었지만, 몇 번 뜨는지는 아직 확인하지 못했습니다.
- 스니펫 내용은 암호화하지 않고 그대로 저장됩니다(내보낸 파일도 같습니다). 스니펫에 비밀번호를 적지 마세요.
- 키체인 창에서 [거부]를 누른 채로 쓰는 동안에는 저장된 비밀번호를 쓰는 연결이 모두 안내 알림과 함께 멈춥니다. 앱을 다시 켜고 [항상 허용]을 누르면 됩니다.
- 연결이 끊겨 "커밋됐는지 알 수 없음"으로 끝난 편집은, 표를 다시 조회해 들어갔는지 먼저 확인하세요(같은 행이 두 번 들어갈 수 있습니다). 다시 저장하려면 검토 창에서 확인 칸을 켜야 합니다.
- 연결 목록의 폴더·접힘·패널 크기는 0.9.0·0.8.20으로 돌아가면 보이지 않지만 연결 자체는 그대로입니다. 다시 0.9.1로 올라오면 다시 보입니다.

## 0.9.0 — 2026-11-08
### 바뀐 점
- **화면이 새로 바뀌었습니다(더 가볍고 빠른 판).** 연결·비밀번호·설정·편집기 파일·실행 기록은 그대로 이어서 씁니다. 처음 실행할 때 그때까지의 자료 사본(앱 데이터 폴더의 `backup-before-0.9.0`)을 먼저 남기고, 무엇을 옮겼는지 요약 창으로 알려 드립니다. 저장은 0.8.20이 읽는 형식 그대로라, 0.8.20으로 돌아가도 연결·설정이 그대로 보입니다.
- **맥: 업데이트 뒤 처음 켤 때 키체인 암호 창이 뜹니다.** 맥 로그인 암호를 넣고 **[항상 허용]**을 누르세요. 이번(0.8.20 → 0.9.0)에는 0.8.20이 따로 저장해 둔 비밀번호를 옮겨 오느라 저장된 비밀번호마다 한 번씩 연달아 뜹니다. 다음 업데이트부터는 앱을 켤 때 **한 번만** 뜨도록 바꿨습니다. 연결할 때는 뜨지 않습니다(비밀번호는 앱 데이터에 암호화해 두고, 여는 열쇠 하나만 키체인에 둡니다). 창에 바로 답하지 못해도 나중에 허용하면 이어서 씁니다. Windows에서는 뜨지 않습니다.
- 키체인 창에서 [거부]를 누르면 연결·연결 테스트 모두 서버에 접속하지 않고(빈 비밀번호를 보내지 않아 계정 잠금 횟수가 늘지 않습니다) 연결 창의 비밀번호 칸으로 안내합니다. 비밀번호를 다시 넣거나, 다음에 연결할 때 [항상 허용]을 누르면 됩니다.
- 실행 계획을 받는 데 오래 걸리면 지난 시간을 보여 주고, 실패하면 [다시 시도] 단추가 나옵니다.
### 알아 둘 점
- 새 화면으로 옮기지 못한 것: 스니펫(새 화면에 아직 없음), 사이드바의 최근 연결 순서·화면 배치, 창 크기·위치. 모두 원래 자리에 그대로 남아 있어 0.8.20으로 돌아가면 다시 보입니다.
- 0.9.0에서 바꾼 연결 비밀번호는 0.8.20으로 돌아가면 반영되지 않습니다(0.8.20은 원래 저장된 값을 씁니다). 거꾸로 0.8.20으로 돌아가 있는 동안 바꾼 비밀번호는, 다시 0.9로 올라온 뒤 그 연결의 비밀번호를 한 번 다시 넣어 주세요(새로 만든 연결은 그대로 옮겨 옵니다).
- 0.8.20으로 돌아가는 방법: https://github.com/smparkuntitle/tessera-releases/releases/tag/v0.8.20 — 0.8.20 설치본을 받아 그 위에 설치하면 연결·비밀번호·설정이 그대로 보입니다(맥은 그때도 키체인 창이 항목마다 한 번 뜹니다). 당시 0.9.0에서는 앱 안 설정 › 진단 › '이전 판으로 돌아가기'에도 같은 안내가 있었습니다.

## 0.8.20 — 2026-11-01
### 바뀐 점
- **숫자 저장 형식 점검(Oracle)** — 메뉴 막대 '데이터 › 숫자 저장 형식 점검(Oracle)…'(또는 명령 팔레트에서 '숫자'). 이전 판(11g 서버는 0.8.16~0.8.18, 12c 이상 서버는 0.8.0-alpha.14·0.8.15~0.8.18)에서 Instant Client 없이 이미 있던 정수 칸을 100·1000·-1200처럼 0이 아닌 100의 배수로 고쳐 저장했다면, 그 값이 Oracle 표준이 아닌 형태로 들어가 검색에 걸리지 않을 수 있습니다. 표를 고르면 먼저 읽기만 해서 몇 칸인지 세고, 원하면 찾은 칸만 한 번에 고칩니다(값은 그대로 · 저장 형식만 표준으로 · 고치기 전 원래 바이트를 파일로 남김 · 트리거가 있는 표는 미리 알림). 자세한 순서는 안내서 7절에 있습니다.
### 고친 점
- MySQL 표 구조 편집에서 열의 주석·형·NULL·기본값을 바꿀 때 AUTO_INCREMENT·unsigned·ON UPDATE CURRENT_TIMESTAMP·열 문자 집합·콜레이션이 사라지던 문제를 고쳤습니다. 이제 원래 속성을 그대로 이어 적고, 지킬 수 없는 열(생성 열 등)은 바꾸기 전에 이유와 함께 막습니다. 다른 열만 바꿀 때 주석 바꾼 열이 빠지던 것도 고쳤습니다.
- Oracle 19c에서 서버를 막 켠 뒤 DDL 보기를 여러 번 열면 '순서가 맞지 않는 가져오기'(ORA-01002)가 이어서 나던 원인을 찾아 고쳤습니다(같은 조회를 다시 실행할 때 열 정의를 다시 보내는 순서). 이제 다시 읽기 없이도 오류가 나지 않습니다.
- Oracle 쿼리 편집기에서 `:NEW`·`:OLD`를 쓰는 트리거를 만들 때 "바인드 값이 필요합니다"로 막히던 문제를 고쳤습니다(Instant Client 없이 연결한 경우).
- PostgreSQL 표의 DDL 보기에 그 표의 트리거(CREATE TRIGGER)가 함께 나오고, 외래 키 대상 표도 스키마까지 적습니다.
- 실제 실행 계획의 안전 장치를 넓혔습니다. SQL Server에서 `USE`·`SET NOCOUNT` 같은 세션 설정이 섞인 문장, MySQL에서 MyISAM 등 되돌릴 수 없는 표를 고치는 문장은 실행하지 않고 이유를 알려 드립니다. MySQL이 실측을 주지 않은 경우에도 예상 계획을 보여 준다는 안내가 붙습니다.
- 숫자 저장 형식 고치기가 마지막 확정 단계에서 연결이 끊기면, '바뀐 것 없음' 대신 '확정됐는지 알 수 없음 — 다시 점검'과 원래 값 파일 위치를 알려 드립니다.
- 정보 창 '바뀐 것'에서 지난 판을 펼쳤을 때 그 판 제목이 위로 다 올라가지 못하던 것을 고쳤습니다.

## 0.8.19 — 2026-11-01
### 고친 점
- Oracle 11g 서버에 Instant Client 없이 연결했을 때, 빈 CLOB·NCLOB·BLOB 칸이 있는 표를 열면 서버 쪽 작업이 비정상 종료되던 문제를 고쳤습니다. 이제 빈 칸은 빈 값으로 보이고 서버에 오류 기록이 남지 않습니다. 업데이트 전에는 11g 서버에서 그런 표를 열지 마시거나 연결 드라이버를 thick으로 두세요.
- Oracle에 Instant Client 없이 연결했을 때 100·1000처럼 끝자리가 0인 숫자를 저장하면 Oracle 규칙과 다른 형태로 들어가, 검색 조건(`= 1000`)에 걸리지 않던 문제를 고쳤습니다. 이미 저장된 값을 찾고 고치는 방법은 안내서에 있습니다.
- Oracle 11g에서 CLOB·BLOB 칸을 비우고 저장하거나, 빈 칸이 섞인 파일을 가져올 때 저장이 거부되던(ORA-24816) 문제를 고쳤습니다.
- Oracle에서 같은 세션이 표 구조를 바꾼 뒤 똑같은 조회를 다시 실행하면 '순서가 맞지 않는 가져오기'(ORA-01002) 오류가 나던 문제를 고쳤습니다. DDL 보기를 여러 번 열 때 같은 오류가 나면 한 번 더 자동으로 읽습니다.

## 0.8.18 — 2026-10-31
### 고친 점
- 쿼리 편집기에서 영문·기호만 있는 줄이 길어지면 커서가 실제 위치보다 오른쪽에 그려지던 것을 고쳤습니다. 이제 방향키로 옮긴 자리와 보이는 커서가 줄 끝까지 맞아서, 지우거나 고칠 때 엉뚱한 글자가 지워지지 않습니다.

## 0.8.17 — 2026-10-25
### 바뀐 점
- 업데이트 노트에서 지난 판을 누르면 그 판의 제목(판 번호·날짜)으로 바로 옮겨 가고, 제목이 위에 붙어 있어 지금 어느 판을 읽는지 늘 보입니다.
- 쿼리 탭을 끄는 동안 끌리는 탭과 놓일 자리 선이 또렷하게 보이고, 원래 자리는 흐리게 남습니다.
- 연결 설정 '고급'의 문자셋을 한 줄짜리 선택 단추로 고릅니다. 체크 상자는 켜짐·꺼짐이 한눈에 보이는 모양으로 바뀌었습니다.
- MySQL에서 실제 실행 계획을 만들 수 없는 문장(표 하나를 고치는 UPDATE·DELETE 등)은 예상 계획을 대신 보여 줍니다. 이때 문장은 실행하지 않습니다.
### 고친 점
- 입력칸의 예시 문구가 실제로 넣은 값처럼 밝게 보이던 것을 흐리게 바꾸고 앞에 '예:'를 붙였습니다. 긴 안내는 칸 아래 설명으로 옮겼습니다.
- 연결 설정의 선택 상자 높이를 입력칸과 맞추고, 지갑 단추 두 개의 크기를 맞췄습니다.
- 안내 문구가 괄호 중간에서 줄이 바뀌던 것과, 업데이트 노트 상자 맨 아래 줄이 반쯤 잘려 보이던 것을 고쳤습니다.

## 0.8.16 — 2026-10-24
### 바뀐 점
- Oracle 11g(11.2)에도 Instant Client 없이 바로 연결합니다. 대소문자를 가리지 않던 옛 방식의 비밀번호도 됩니다. Instant Client는 꼭 필요한 경우에만 쓰고, 그때는 이유를 연결 진단에 보여 줍니다.
- Oracle Cloud 지갑(zip)을 가져와 보안 연결로 붙습니다.
- 쿼리 탭을 끌어서 순서를 바꿀 수 있습니다. 키보드로도 옮길 수 있고, 바꾼 순서는 다시 열어도 그대로입니다.
- 새 쿼리 탭을 ⌘T(Windows는 Ctrl+T), '파일 › 새 쿼리 탭', 명령 팔레트, 연결 우클릭, 탭 줄 빈 곳 두 번 누르기로 엽니다.
- 연결 설정 '고급'에 '클라우드' 칸이 생겼습니다. AWS·Azure·Google Cloud·Oracle Cloud 중 고르면 그에 맞는 인증·보안 연결 칸만 나타납니다. 호스트 주소가 클라우드 주소로 보이면 한 줄로 알려 드리고, 설정은 직접 켜실 때만 바뀝니다.
- 업데이트를 받는 동안 진행률(받은 크기·남은 시간)과 설치·다시 시작 단계를 보여 줍니다.
- 업데이트 알림과 정보 창에서 이번 판에서 바뀐 점을 읽을 수 있고, 지난 판들의 노트도 볼 수 있습니다.
- 앱 이름은 어디서나 'Tessera'입니다. 버전은 정보 창·업데이트 안내·프로그램 목록의 버전 칸에만 보입니다.
### 고친 점
- 오류 안내 문구와 업데이트 안내에 남아 있던 옛 버전 표기를 지웠습니다.
- 예전 판에서 11g 연결에 Instant Client를 쓰도록 정해져 있던 연결도, 이번 판에서는 먼저 Instant Client 없이 연결해 봅니다. 그렇게 못 할 때는 비밀번호를 보내기 전에 멈추고 Instant Client로 넘어갑니다.
- 클라우드 로그인 토큰은 서버 인증서를 확인하는 보안 연결로만 보냅니다.
### 알아 둘 점
- 클라우드 로그인 토큰은 저장하지 않습니다. 연결할 때마다 이 컴퓨터의 AWS·Azure·Google Cloud 로그인 정보에서 새로 받습니다.
- 맥에서 새로 설치하면 앱 이름이 'Tessera'로 바뀝니다. 예전 0.7을 같은 이름으로 설치해 두었다면 덮어쓸지 묻습니다. 앱 안에서 업데이트한 경우에는 원래 이름이 그대로 남습니다 — 바꾸려면 앱을 끈 뒤 응용 프로그램 폴더에서 이름을 'Tessera'로 바꾸면 됩니다.
- 내려받기 파일 이름에 버전이 없어졌습니다. 설치본 저장소 첫 화면의 단추는 늘 최신 판을 내려받습니다.

## 0.8.15 — 2026-10-24
### 바뀐 점
- 앱이 새 버전을 스스로 확인하고, 원하면 바로 설치한 뒤 다시 시작합니다. 메뉴와 명령 팔레트의 '업데이트 확인'으로 직접 확인할 수도 있습니다.
- 인터넷이 없는 Windows PC용 설치본이 따로 있습니다. 관리자 권한 없이 설치됩니다.
- 엑셀이나 다른 표에서 복사한 내용을 결과 표에 바로 붙여 넣습니다. 행 머리에 붙이면 새 행이 되고, 저장하기 전에 바뀌는 내용을 한 번 더 보여 줍니다.
- 표와 결과를 CSV·TSV·엑셀·JSON·INSERT 문으로 내보내고, CSV·TSV·엑셀 파일을 표로 가져옵니다. 개체 목록 우클릭, '데이터' 메뉴, 명령 팔레트, 결과 머리 어디서든 시작합니다. 아주 큰 표도 메모리를 거의 쓰지 않고 끝까지 내보냅니다.
- DBeaver·SQL Developer·DataGrip에 저장해 둔 연결 목록을 가져옵니다. 비밀번호는 가져오지 않고, 처음 연결할 때 한 번 입력하면 됩니다.
- Oracle Instant Client를 앱이 스스로 찾아 쓸 수 있는지 알려 줍니다. 인터넷이 없는 PC에서는 Instant Client zip 파일을 앱으로 가져와 쓸 수 있습니다.
- tnsnames 항목이 수천 개여도 바로 찾습니다.
- 연결 목록 순서를 끌어서 바꾸거나 Alt+↑/↓로 옮깁니다.
- 메뉴에 보이는 단축키 표시를 끌 수 있습니다.
- Amazon Aurora PostgreSQL에 연결합니다. 인증서 확인, IAM 로그인, 잠든 Serverless DB가 깨어날 때까지 기다리기, 읽기 전용 주소 알림을 지원합니다.
- 쿼리 탭마다 자기 DB 세션을 씁니다. 한 탭에서 연 트랜잭션이 다른 탭과 섞이지 않습니다.
### 고친 점
- 오래된 Oracle(11g, US7ASCII)에서 따옴표 한글 별칭, FOR UPDATE, 주석 속 이모지, 'DD-MON-RR' 날짜 입력이 이전 판보다 못하던 것을 고쳤습니다. Instant Client로 연결해도 한글 글자가 '???'로 저장되지 않습니다.
- 표에서 날짜 칸을 고쳐 저장할 때 값이 제대로 전달되지 않던 문제를 고쳤습니다.
- 창 닫기 단추나 ⌘Q로 끝낼 때 커밋하지 않은 작업이 있으면 먼저 묻습니다.
- 맥 자동 대문자 때문에 로그인이 실패하던 것을 고쳤습니다.
- 변경 검토 창의 행 번호가 화면의 행 번호와 같아졌습니다.
- Windows 아이콘과 단추의 둥근 모서리가 깨끗하게 보입니다.
### 알아 둘 점
- 맥에서 업데이트한 뒤 처음 연결할 때 키체인 접근을 한 번 물을 수 있습니다. 허용을 누르면 됩니다.
- 드물게 Oracle에서 '인출 순서' 오류가 나면 오류 창의 '문제 보고 묶음 만들기'로 기록을 보내 주세요. 비밀번호와 데이터 값은 담기지 않습니다.
- 이번 판부터 버전을 0.8.15처럼 세 숫자로 적습니다. 예전 판을 쓰고 있어도 새 판으로 알아보고 업데이트합니다.
