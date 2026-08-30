# 사주 퍼널 실사 캡처 — studio.thebeni.ai/saju vs 용용사주 (2026-08-30)

목적: `docs/saju-conversion-plan-v1.md` §1 가정 체크리스트(C1~C6)의 실측 검증 + 용용사주 인트로/페이월 벤치마크 실물 캡처.

방법: 사전 설치된 Chromium(Playwright CDP)으로 라이브 페이지를 렌더링해 텍스트 추출 + 풀페이지 스크린샷(`docs/research/assets/`). 모바일 뷰포트(390px) 기준. 결제는 결제수단 선택 화면까지만 진행하고 중단. 로그인 벽 뒤(thebeni)는 페이지 JS 번들의 문자열 분석으로 보강.

**확인 한계(실패 기록)**
- thebeni 로그인은 구글 OAuth 또는 이메일 6자리 OTP뿐이라 이 환경에서 코드 수신이 불가 → **로그인 이후 화면(페이월 실물, 결제 UI)은 직접 보지 못했고**, 해당 부분은 `/saju/result` 페이지 JS 번들에서 추출한 문자열로 대체(아래에 출처 표기). 결제수단(스트라이프 여부 등)은 미확인.
- 접속 자체는 차단 없음(지역 제한·봇 차단 미감지). 단 이 환경의 이그레스 프록시가 브라우저 기본 TLS 설정과 충돌해 TLS 1.2 강제로 우회함 — 실사 내용에는 영향 없음.

---

## 1. studio.thebeni.ai/saju 퍼널 (실측)

**요약: 문서의 사전 가정과 달리, 이 퍼널은 이미 "용용형" 구조를 상당 부분 갖추고 있다.** 비로그인 정보입력 → 무료 부분 결과 → 잠금 섹션 → (로그인) → $9.99 단건 결제. 크레딧/구독 게이트 아님. 타깃도 국내가 아니라 **영어권**(전체 영어 카피, USD 가격)이고, 파는 것은 "운세 리포트"가 아니라 **"운명의 상대 얼굴 공개 + 영상통화"**다.

### 1-1. 랜딩 `/saju` — `assets/thebeni-saju-01-landing.png`

- 헤드라인: **"Someone is written in your chart. Want to see their face?"**
- 설명 블록 "What is Saju?": "Saju is a birth-chart reading from East Asian astrology. Your birth hour, day, month, and year map your destiny — and the partner your chart is missing."
- 중간에 남성 인물(매치 캐릭터) 영상 썸네일 캐러셀.
- 후기 캐러셀(이름+별 5개, 서양 여성 이름): 예)
  - Emma: "I thought the face reveal was the best part... Then it actually let me video call him."
  - Zoe: "No way... 😭 I actually ended up talking to my soulmate."
  - Madison: "I downloaded it as a joke lol. Now I'm opening the app every single day."
- 사회적 증거 배지: **"🔥 12,524 found their soulmate"**
- 단일 CTA: **"Begin my reading"** / 하단 보조 카피 **"About 2 minutes · Free to start"**
- 가격 표시: **없음** (랜딩 전체에 가격·플랜·크레딧 언급 전무)

### 1-2. 정보입력 `/saju/questions` — 6스텝, **비로그인** — `assets/thebeni-saju-02-step1.png`(스텝 구조), `05~08`(모바일 개별 스텝)

| 스텝 | 질문(원문) | 보조 카피 / 입력 |
|---|---|---|
| 1/6 | "What should we call you?" | "Your full name is woven into your reading, so use the one on your records." — 이름 텍스트 입력 |
| 2/6 | "How do you identify?" | Male / Female / Nonbinary or Other |
| 3/6 | "When's your birthday?" | Solar/Lunar 토글 + 월·일·년 셀렉트. "This is the heart of your reading." |
| 4/6 | "What time were you born?" | 시간 피커 + **"I don't know my birth time"** 스킵 버튼 |
| 5/6 | "Who are you drawn to?" | Men / Women — "This is who we'll look for in your chart." |
| 6/6 | "Choose their background" | 인종 다중선택 + "Open to all" |

완료 즉시 `/saju/result/<uuid>`로 이동(로딩 연출 짧음). 로그인·이메일 요구 없음.

### 1-3. 무료 결과 `/saju/result/<uuid>` — 선분석 후결제 구조 — `assets/thebeni-saju-09-after-questions.png`

무료로 즉시 공개되는 것(탭: Chart / Elements / You / Match):
- 사주명식 풀테이블(Four Pillars Chart): 십신·천간·지지·지장간·12운성까지. 일간 요약 "庚 — Yang Metal · Day Master · Moderate".
- Five Elements % + "Elements balance"(Lacking/Excess 라벨) + "How strong you run" 게이지.

잠긴 것(로그인 유도):
- "Your Pattern": **"Your reading is ready — Sign in free to unlock how your chart loves, thinks, and moves."**
- "Your Match": **"Sign in to see who your chart points to"** + `LOCKED` 카드 5장(제목은 보여주고 본문 잠금):
  - "Where and how you meet" / "The year your window opens" / "The exact spot you meet" / **"His name and his face"** / "Their first words to you"
- 하단 고정 CTA **"Continue"** → `/saju/login?redirect=...` / 보조 카피 "Sign in free to see who your chart is pointing to."
- **이 시점까지 가격 노출 없음.**

### 1-4. 로그인 `/saju/login` — `assets/thebeni-saju-11-login.png`, `12`, `13`

- 헤드라인: "Your reading is ready — Sign in free to unlock your full love fortune and Saju report."
- 수단: **"Continue with Google"** / **"Continue with email"** → 이메일 입력 → **6자리 OTP** ("We sent a 6-digit code to ... Enter it here — no need to leave this page.")
- `/saju/payment`는 비로그인 접근 시 로그인으로 리다이렉트 확인.

### 1-5. 로그인 벽 뒤 (JS 번들 `app/saju/result/[id]/page-*.js` 문자열 분석 — 실물 미확인)

- 페이월 CTA: **"Unlock $9.99"** → 링크 `/saju/payment?reading=<id>`
- 가격 카피(원문): **"$9.99 once" " / no subscription, no renewal"** / **"Your birth details" " are never sold or shared"**
- 매치 섹션: "Unlock to see your destined match", "Their work unlocks with your match", 헤드라인 "Meet Your …"
- 면책 문구: "A character written from your chart. Not a real person, and not a prediction about one."
- 즉, 가격은 **USD 단건 $9.99 확정가**(크레딧 아님, 구독 아님). 원화·간편결제 흔적은 번들에서 발견 못함. 결제 페이지 번들은 비로그인으로는 로드가 안 돼 **결제수단 미확인**.

### 1-6. 계측 (JS 번들에서 확인된 이벤트명, PostHog/Segment 로드 확인)

`saju_landing_viewed, saju_landing_scroll, saju_landing_engaged, saju_landing_cta_visible, saju_login_viewed, saju_login_method_selected, saju_otp_sent, saju_otp_verified, saju_login_succeeded, saju_login_failed, saju_result_viewed, saju_result_tab_clicked, saju_result_scroll_depth, saju_result_signin_cta_clicked, saju_paywall_viewed, saju_unlock_cta_clicked, saju_portrait_failed`

- 랜딩→결과→페이월→언락 CTA까지 촘촘함. **미확인: 정보입력(질문 스텝) 이벤트와 checkout/purchase 단계 이벤트**(결제 페이지 번들 미확보라 부재 단정은 불가).

---

## 2. 용용사주 880055 "만신할매" (실측)

### 2-1. 인트로 `/bot/880055/intro` — `assets/yongyong-880055-01-intro.png`

섹션 순서대로:
1. **시네마틱 히어로**: 풀블리드 무당 캐릭터 일러스트+사운드 유도 버튼("사운드를 켜세요"). 타이틀 "만신할매", 서브 **"만(萬)의 신을 부리는 큰무당"**. 페이지 타이틀: "만신할매 사주, 신점으로 짚어내는 나의 운명".
2. **티저 3장(반말 신점 톤 + 마스킹)**:
   - 01 "재물문이 열리는 때는 **OO월** 놓치면 다시 닫혀."
   - 02 "**20XX년 X월**에 만나는 그 사람, 네 짝이 아니여."
   - 03 "미래 배우자는 **ㅇㅇㅇㅇ**에 만나게 될 것이야."
3. **리포트 목차**(섹션 헤딩으로 노출): 네 팔자에 새겨진 사주명식 / 오행의 균형과 취약점 / 향후 3개월, 들어오는 액신(厄神) / 위기를 기회로 바꾸는 개운법 / 대운의 흐름과 수호신 / 영역별 풀이 — 재물·연애·이직 / 만신할매가 짚어주는 결정적 타이밍
4. **리뷰**: "★ 5.0 (116 개)" + "용용사주 유저들의 200% 실제 후기입니다." 마스킹 이메일(`Cho****@naver.com`)+일주(임오일주 등)+별점+날짜, 페이지네이션 "1 / 28". SSR 초기값에는 장문 후기 6개가 심어져 있고(7월 날짜), 클라이언트가 최신 후기로 교체 — 즉 **첫 페인트용 큐레이션 후기 + 실후기 혼합 운영**.
5. **스티키 CTA 바**: "🔥 **31,456명이 만신할매를 만났어요**" + 단일 CTA **"만신할매 사주 보기"** → `/bot/880055/form`
- **인트로에 가격 표기 없음** (정가/할인 앵커는 결과 페이지의 결제 시트에서 처음 등장).

### 2-2. 정보입력 `/bot/880055/form` — 캐릭터 대사형 위저드, **비로그인** — `assets/yongyong-880055-02-form.png`~`08-submit.png`

| 스텝 | 캐릭터 대사(원문) | 입력 |
|---|---|---|
| 성별 | "처음 보는 얼굴이로군... 자네 성별이 어찌 되는가?" | 남자/여자 (선택 즉시 자동 진행) |
| 생일 | "미래가 궁금한 게로군 생일부터 일러주게" | 양력/음력 + `1999.01.01` 형식 |
| 시간 | "길일에 태어난 자로군 태어난 시간도 일러주게" | 시각 + **"시간모름"** |
| 연애 상태 | "그렇군, 연애 상태는 어떠한가?" | 솔로/썸타는 중/연애 중/부부예요/얼마 전에 헤어졌어요 |
| 직업 | — | 학생/일을 구하고 있어요/직장인이에요/사업해요 |
| 이름 | "이제 마지막이네 이름을 알려주게" | 이름 → CTA **"내 팔자 보기"** |
| 이메일 | "내 그대의 사주 풀이를 보내주겠네 **이메일을 알려주게**" | 이메일 → CTA "만신할매 풀이 보기" |

- 회원가입/비밀번호 없음. **이메일 1개만 수집**(리드 확보 + 결과 재접근용). 형식만 검증(`example.com`도 통과).

### 2-3. 무료 결과+페이월 `/bot/880055/result` — `assets/yongyong-880055-09-afteremail.png`

- 오프닝 훅(개인화): **"2027년 4월, 이때를 놓치면 큰돈은 못 벌어."** / "어찌 알긴! 네 팔자에 다 새겨져 있는데."
- **실데이터 무료 공개**: 사주명식 표(경술일주 · 일간 金 등 전체), 오행 개수(木1 火2 土1 金2 水2)+해설.
- **마스킹 페이월(블러 아님)**: 문장 안 핵심 값만 가림 — "XXXXX 시기 판단이 흐려지는 취약점이…", "허니, **OO월**에 오가는 돈 얘기가 화근일 수밖에."
- 공포 훅 섹션: "향후 세 달, 너한테 액운이 가득혀." → 액신 이름 공개 "**파복귀(破福鬼)**" + "특히 OO월이 고비여. 그때 도장 찍는 일, 절대 서두르지 말어."
- **잠금 카드**: 대운의 흐름 / 재물운 / 연애운 / 이직운 — 각각 차트를 가리고 **"🔒 만신할매 리포트 확인하기"** 버튼 + 무료 한 줄 조언은 제공("새는 돈부터 막아라." / "붙잡지 말고 놓아줘라." / "지금 사표 내면 후회하니 참아라.").
- 스토리 아웃트로(퇴장 연출): "내 바빠서 이만 가봐야겠네. … 그 타이밍이 궁금한가? 내 굿이 끝나는 대로 정확한 때를 알려주지. 한 번 들어보겠나?"
- 후기 재노출 후, 하단 고정 바: **"이 가격은 00:16:33 뒤 사라져"(실시간 카운트다운)** + CTA **"만신할매 풀이 받기"**.

### 2-4. 가격 시트 — `assets/yongyong-880055-10b-price-sheet.png`

| 상품 | 정가(취소선) | 할인 | 판매가 |
|---|---|---|---|
| 만신할매 사주 | 69,900원 | **-49%** | **35,900원** |
| 만신할매 X 자미두수 총운 `인기` "[7일 한정] 내 평생 운명의 큰 그림을 한 번에!" | 119,300원 | -54% | 54,900원 |
| 인생 책임 패키지 "자신 있습니다, 인생을 책임지는 프리미엄 운세 패키지" (만신할매 사주+자미두수+재물운) | 169,800원 | -60% | 67,900원 |

- "쿠폰 · 추천 코드 입력" + 단일 CTA "구매하기". **업셀이 페이월 시트 안에서 번들로** 이뤄짐.

### 2-5. 결제수단 `/payments/880055` — `assets/yongyong-880055-11-checkout.png` (여기서 중단)

- 간편결제: **카카오페이 / Npay / 토스 퀵계좌이체(0.3% 즉시할인) / 토스페이**
- 신용·체크카드: 신한/하나/삼성/롯데/토스뱅크/현대/KB국민/비씨/농협/카카오뱅크/케이뱅크/우리 등 전체 리스트.
- 로그인·회원가입 없음(이메일만으로 결제 직전까지 도달).

---

## 3. 다른 용용 봇 인트로 비교

### 880003 임신운 — `assets/yongyong-880003-01-intro.png`
- **목차가 가장 상세**: "임신운 사주 미리보기"(임신까지 남은 기간/사주 속 자녀 수/임신 시기…) + "리포트 상세"(임신 시기/우리 아이는 어떤 아이일까/나는 어떤 부모일까/미리 보는 태몽 이야기/행복한 준비를 위한 조언…) 2단 구성.
- 리뷰 **★ 4.9 (1,974 개)**, 장문 감정 후기 위주(예: "…임신되면 😍 잊지않고! 반드시 찾아서오게요♡♡").
- 사회적 증거: "🍼 36,783명이 확인했어요" + CTA "임신운 사주 시작하기". 가격 없음.

### 880033 정통사주 — `assets/yongyong-880033-01-intro.png`
- 훅이 다름: **D-day 카운트다운** "당신의 인생이 바뀌는 날 **D-25**".
- 티저 3개: "2027년 인생이 크게 바뀝니다." / "9월에 재물운 최고점을 찍습니다." / "당신이 피해야 할 악인은 눈매한 사람입니다."
- 리뷰 ★ 5.0 (857 개) + **실시간 행동 알림 "방금 1명이 사주를 확인했어요!"** + CTA "나의 운명 바로 확인하기".

공통 패턴: 캐릭터/컨셉 훅 → 마스킹 티저 3개 → 리포트 목차 → 별점+건수+마스킹 이메일 후기 대량 → 이용자 수 카운터 → 단일 CTA. **가격은 인트로에 없고 무료 분석 결과 뒤 시트에서 정가 취소선과 함께 첫 등장.**

---

## 4. 체크리스트 C1~C6 실측 답 (saju-conversion-plan-v1.md §1)

| # | 확인 질문 | 실측 답 | 근거 |
|---|---|---|---|
| C1 | 결제(또는 사주 시작) 전에 회원가입/로그인을 요구하는가? | **부분적 예** — 사주 시작·정보입력·무료 결과까지는 비로그인. 그러나 **페이월 진입(잠금 해제)과 `/saju/payment` 앞에 로그인(구글 OAuth 또는 이메일 6자리 OTP) 필수** | §1-3, §1-4: 결과 페이지 "Sign in free to unlock…", `/saju/payment` → 로그인 리다이렉트 실측. 용용은 이메일 1개만 받고 결제수단 화면까지 감(§2-2, §2-5) |
| C2 | 가격이 "크레딧"으로 표시되는가? (원화 확정가 아님) | **아니오(크레딧 아님)** — **USD 단건 확정가 $9.99** ("$9.99 once / no subscription, no renewal"). 단, 원화도 아니고 **비로그인 구간에서는 가격이 전혀 노출되지 않음**(가격 인지 시점이 로그인 뒤) | §1-5 JS 번들 원문. 실물 화면은 미확인(OTP 한계) |
| C3 | 사주를 보려면 구독(Plus/Creator)이 필요한가, 크레딧 충전이 구독자 전용인가? | **아니오** — 단건 $9.99, "no subscription, no renewal" 명시. 구독·크레딧 게이트 흔적 없음 | §1-5. 결제 화면 실물은 미확인 |
| C4 | 무료 제공이 "일부 결과"가 아니라 "체험 대화 몇 턴"인가? | **아니오** — 이미 선분석 후결제: 사주명식·오행 풀테이블을 무료로 즉시 공개하고 핵심(매치 5개 항목)을 잠금 | §1-3 실측. 다만 용용 대비 무료 구간의 "개인화된 해석 문장"이 얇음(표·게이지 위주, 서사 없음) |
| C5 | 결과물이 열린 채팅인가, 목차 있는 유한한 리포트인가? | **리포트형(채팅 아님)** — 탭 구조 결과 페이지 + 잠금 항목 리스트(lockedAnswers). 언락 후 실물 분량·목차는 **미확인** | §1-3, §1-5. 상품 본질은 리포트라기보다 "매치 캐릭터 공개"(랜딩 후기들이 영상통화 언급 — 앱 연계 추정) |
| C6 | 랜딩→정보입력→결과→페이월→결제 각 단계 이벤트 계측이 있는가? | **대체로 예** — saju_* 이벤트 17종(landing/login/OTP/result/paywall/unlock CTA) + PostHog·Segment 확인. **미확인/공백 의심: 정보입력 스텝 이벤트, checkout_start·purchase_complete급 결제 이벤트** | §1-6. 결제 페이지 번들 미확보라 부재 단정 불가 |

### 플랜 문서에 대한 함의 (실측 후 코멘트)

1. **전제 수정 필요**: 플랜 v1의 "크레딧·구독 게이트에서 떼어내라(CV-2)"는 이미 돼 있다. 현행 퍼널의 실제 구조적 차이는 ① **결제 전 로그인 벽(C1)** ② **비로그인 구간 가격 무노출(C2)** ③ 무료 구간 해석 서사·감정 훅 부족(용용 §2-3 대비) ④ 페이월에 앵커/할인/타이머/번들 업셀 부재.
2. **타깃 확인**: 현행 `/saju`는 영어·USD·"소울메이트 얼굴+영상통화" 훅의 글로벌 퍼널. 플랜 v1이 가정한 국내(원화·카카오페이·용용 경쟁) 퍼널과는 시장이 다르다 — 국내판을 만들 것인지, 글로벌 퍼널을 최적화할 것인지부터 결정 필요.
3. 용용에서 확인된 이식 후보: 이메일만 받는 비로그인 결제, 결과 내 마스킹(OO월/XXXXX)형 페이월, 정가 취소선+할인+타이머, 페이월 시트 내 번들 업셀, 캐릭터 대사형 정보입력.

---

## 부록: 캡처 파일 목록 (docs/research/assets/)

| 파일 | 내용 |
|---|---|
| thebeni-saju-01-landing.png | /saju 랜딩 전체 |
| thebeni-saju-02-step1.png | 질문 위저드(데스크톱 폭, 스텝 구조 전개) |
| thebeni-saju-05~08-*.png | 질문 스텝 3~6 (모바일 폭) |
| thebeni-saju-09-after-questions.png | 무료 결과+잠금 섹션 전체 |
| thebeni-saju-11~13-*.png | 로그인(수단 선택→이메일→OTP) |
| yongyong-880055-01-intro.png | 만신할매 인트로 전체 |
| yongyong-880055-02~08-*.png | 정보입력 위저드 각 스텝(성별~이메일) |
| yongyong-880055-09-afteremail.png | 무료 결과+마스킹 페이월 전체 |
| yongyong-880055-10-paywall.png / 10b-price-sheet.png | 가격 시트(풀페이지/뷰포트) |
| yongyong-880055-11-checkout.png | 결제수단 선택 화면 |
| yongyong-880003-01-intro.png | 임신운 인트로 전체 |
| yongyong-880033-01-intro.png | 정통사주 인트로 전체 |
