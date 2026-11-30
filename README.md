# 버거퀸 키오스크 설문 배포 안내

## 파일
- `drink-first/index.html` : **A 음료 먼저** 버전 키오스크 (음료 → 메뉴 → 사이드)
- `food-first/index.html` : **B 음식 먼저** 버전 키오스크 (메뉴 → 사이드 → 음료)
- `index.html` : 입구 페이지. 들어온 응답자를 위 두 버전 중 하나로 반반 무작위 배정합니다.
- `admin/index.html` : 관리자 대시보드. 구글폼 응답 CSV를 올리면 조건별 결과와 가설 비교를 보여 줍니다.

두 버전 파일은 `CONFIG.condition`("a" / "b")과 `CONFIG.randomize` 두 줄만 다르고 나머지는 같습니다. 메뉴나 문구를 고칠 때는 두 파일을 함께 고치면 됩니다.
주문이 끝나면 구글폼으로 이동하며, 고른 메뉴가 폼의 주문 문항에 미리 채워집니다. 주문번호 첫 글자(A/B)가 조건입니다.

## 응답자에게 보낼 링크 (GitHub Pages 기준)
- 음료 먼저(A): `https://koreatechbigdatalab.github.io/burgerqueen_-/drink-first/`
- 음식 먼저(B): `https://koreatechbigdatalab.github.io/burgerqueen_-/food-first/`
- 무작위 배정: `https://koreatechbigdatalab.github.io/burgerqueen_-/` (A/B 중 하나로 자동 이동)
- 대시보드: `https://koreatechbigdatalab.github.io/burgerqueen_-/admin/`

조건별로 따로 모을 때는 A, B 링크(또는 QR)를 응답자 집단에 번갈아 나눠 주세요. 같은 사람이 한 링크만 받도록 하면 됩니다.
고정 버전은 주소 뒤에 `#drink-first`, `#food-first`, `?v=a`를 붙여도 조건이 바뀌지 않습니다.
주소 뒤에 `?reset=1`을 붙이면 진행 상태를 지우고 처음부터 시작하고, `?setup=1`을 붙이면 화면 위에 연구자용 안내(현재 조건)가 표시됩니다.

## 올리는 방법 (GitHub Pages)
1. 저장소 Settings → Pages → Build and deployment에서 Source를 "Deploy from a branch", Branch를 `main` / `(root)`로 두고 저장합니다.
2. 1~2분 뒤 위 주소들이 열립니다.

Netlify, Vercel, 학교 웹 계정 등 정적 파일을 올릴 수 있는 곳이면 폴더 구조를 그대로 올리면 됩니다.

## 주문번호 자동 입력 (설정 완료)
구글폼의 "주문번호" 단답형 문항(entry.1804673271)에 키오스크가 주문번호를 자동으로 채워 보냅니다. 응답자는 적거나 붙여 넣을 것이 없습니다.
주문번호(예: A-Z-D-FO-7Q2)의 첫 글자가 조건(A 음료 먼저 / B 음식 먼저)이고, 대시보드가 이 열로 조건과 주문 내용을 복원합니다.
폼에서 그 문항을 지우거나 새로 만들면 entry 번호가 바뀌므로, 두 버전 파일의 `CONFIG.entries.orderCode`를 새 번호로 고쳐야 합니다.

## 대시보드 사용
1. 구글폼 응답 탭 → 스프레드시트 보기 → 파일 → 다운로드 → CSV
2. `admin/index.html`에서 CSV 업로드
3. 직접 호스팅한 경우에는 응답 시트를 "파일 → 공유 → 웹에 게시 → CSV"로 게시하고 그 주소를 넣어 두면 매번 내려받지 않아도 됩니다.

## QR 코드
`qr/` 폴더에 링크별 QR이 들어 있습니다.
- `QR_A_음료먼저.png`, `QR_B_음식먼저.png`, `QR_무작위배정.png` : 참여자에게 보여 주는 카드 (조건 이름은 적혀 있지 않고 A/B 표시만 있음)
- `QR_연구자용_한장.pdf` : 세 QR과 조건 설명을 한 장에 모은 연구자용 인쇄물
