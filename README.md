픽핏 (PickFit) — 나에게 맞는 프로그램·스토어 앱 TOP 3
====================================================

무엇인가요
- 고민 한 줄(자연어)과 빠른 질문 5개로 니즈를 6축(시간 절약 · 비용/수익 · 학습 · 보안/프라이버시 · 재미/몰입 · 모바일 즉시성)으로 재고,
  내장된 프로그램 34개와 스토어 인기 앱 36종 중 딱 셋을 추려 주는 추천기입니다.
- 결과 화면: 니즈 지문(지문 코드 + SVG 레이더 + 축 막대), TOP 3 카드(적합도 %, 추천 이유, 다른 후보보다 나은 점, 약한 축, 주의점),
  6축·난이도·하루 분·기기·준비를 나란히 놓은 비교표, 아깝게 밀린 후보 4개.
- 프로그램 목록 탭: 34개 전체를 태그·검색·분류로 훑고, 내 후보를 직접 추가(이름·설명·태그·축 강점·난이도·하루 분)하거나
  CSV/JSON으로 불러와 그 안에서만 셋을 고를 수 있습니다.
- 📱 스토어 인기 앱 추천 모드(2026-12-19 추가): App Store·Google Play에서 바로 받아 쓰는 실제 앱 36종을
  같은 니즈 6축으로 재어 TOP 3를 추립니다. 기종(iPhone/Android/둘 다) · 요금·광고(완전 무료 / 무광고·저광고 /
  인앱결제 포함) · 목적(12개 분류) 필터, 각 앱의 맞춤 추천 이유·장점·주의·단점, 실제 스토어 상세 링크 제공.
  기준일 2026-12-19 · 요금·평점·기능은 스토어에서 수시 변동(허위 평점·가격 수치 없음).
- 음성·명령 실행(2026-12-19 추가): 지원 브라우저(Web Speech API)에서 "스토어 앱 모드", "웹 도구 모드",
  "검색 수면", "결과", "설정 열기", "추천 받기", "초기화"를 말하거나 입력. 앱 안 브라우저 등 미지원 환경은
  키보드 받아쓰기·입력으로 자동 폴백, 파괴적 초기화는 확인 모달을 거칩니다.
- 보관 탭: 즐겨찾기(프로그램·스토어 앱 공통), 비교 이력(삭제 되돌리기), JSON 백업/복원, 전체 초기화 경고.
- 4개국어(한국어 · English · 日本語 · 中文), 라이트/다크/세피아, 글자 크기·여백, 하단 ⚙️ 화면 설정 하나로 통합.

안전성
- 모든 계산은 100% 브라우저 안에서 결정적으로 수행됩니다. 서버·로그인·추적·광고·외부 API 호출이 없습니다.
- 입력·결과·후보는 이 브라우저(localStorage)에만 저장되며 어디로도 전송되지 않습니다.
- 추천은 참고용이며, 무엇을 쓸지에 대한 최종 판단과 책임은 이용자 본인에게 있습니다(이용약관 9조항 · 면책 고지 내장).

올리는 방법
1. 이 폴더의 파일을 그대로 정적 호스팅에 올립니다(GitHub Pages, Cloudflare Pages 등). index.html 이 루트에 오도록 하세요.
2. GitHub Pages 라면 Settings → Pages → Deploy from a branch → main / (root).
3. 모두 상대 경로라 하위 폴더에 올려도 동작합니다.

구성
- index.html            앱 전체(HTML+CSS+JS 한 파일, 외부 요청 없음)
- manifest.webmanifest  PWA 설치 정보
- sw.js                 오프라인 캐시(같은 출처 파일만)
- og-image.png          공유 카드(1200×630)
- robots.txt, sitemap.xml
- icons/                192 · 512 · maskable · apple-touch

────────────────────────────────
English
- PickFit turns one line about what bothers you into six needs axes, then picks three programs out of 34
  (or, in the 📱 Store mode, three store apps out of 36 real App Store / Google Play listings — as of 2026-12-19),
  with a radar fingerprint, ranked cards, match scores, reasons, pros/cons, a side-by-side table and full disclaimer.
- Voice & command bar (Web Speech API on supported browsers, typing fallback elsewhere): store app mode,
  web tool mode, search <word>, results, open settings, recommend, reset (with confirmation dialog).
- Everything is computed on the device. No server, no accounts, no tracking, no external requests.
- Works offline once installed. Four languages. Light / dark / sepia themes.
