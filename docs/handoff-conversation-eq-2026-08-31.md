# 핸드오프 — 베니 대화 자연스러움·EQ 프로젝트 (2026-08-31)

이전 세션: https://claude.ai/code/session_01FChznKRXJ5SNw4Cn1ZW25J ("베니+ 대화 자연스러움 개선", iOS발 클라우드 세션)
이 문서 하나로 새 세션이 제로 컨텍스트에서 풀로 이어갈 수 있게 쓴 인수인계서. **시크릿 없음(공개 레포) — 키 이름만 언급.**

---

## 0. 프로젝트 한 줄

베니/베니스튜디오의 "로보틱하고 노잼"인 대화를 **매일 찾는 컴패니언**으로. 원칙: **같은 계정 = 앱과 웹에서 같은 컴패니언**(같은 기억·같은 엔진·이어지는 히스토리). 진단 결과 문제의 뿌리는 프롬프트가 아니라 **배선**(웹/앱 엔진 두 벌 디버전스, 앱 경로 기억 미축적, Beni 기억 구조적 불가)이었고, 그 배선(S1)까지 완료된 상태.

## 1. 레포 지도

| 레포 | 역할 | 기본 브랜치 | 이 프로젝트에서 한 일 |
|---|---|---|---|
| `bagel-labs-beni/the-beni` | 기획 문서 (⚠️ **public**) | — | 로드맵·핸드오프 문서 (브랜치 `claude/beni-conversation-naturalness-735pmq`, **미머지**) |
| `bagel-labs-beni/studio-beni` | 대화 서버 (studio.thebeni.ai, Next.js+Prisma+MySQL) | main | 플레이그라운드 + S1 파리티 배선 **머지됨** |
| `bagel-labs-beni/alterim-beni` | 로그인/결제/어드민 (app.thebeni.ai) | master | 어드민 Prompt Playground 탭 **머지됨** |
| `bagel-labs-beni/beni_app_client` | Flutter 앱 | — | 무변경 (S2 선발화 때 클라 작업 필요) |

DB는 studio-beni와 alterim-beni가 **공유**(HANDOVER 주의: `prisma db push` 조심). 인증 쿠키 `.thebeni.ai` 도메인 공유(SameSite=Lax) → app↔studio iframe/세션 공유 가능.

## 2. 완료 내역 (커밋 포인터)

### studio-beni main
- `3e90121` — **플레이그라운드 + 엔진 패키지** (신규 파일만, 프로드 동작 무변경)
  - `src/engine/` — 제품 무관 공용 코어: `conversationEngineV2.ts`(캐논 엔진 텍스트) · `conversationEngineV1.ts`(구판, 비교용) · `buildStack.ts`(샌드박스 조립기, 프리셋 3종: app-current(pre-S1)/web-current/vnext) · `rubric.ts`(정량 지표+judge 6차원+pairwise) · `schemes.ts`(single/affect-read/two-pass) · FIRST_MEETING 블록·curiosity agenda 초안 포함
  - `/playground` (어드민/크리에이터 전용, DB 무접촉 샌드박스): 스택 인스펙터 / A/B 챗랩(AI 선발화 테스트·기억 추출 프리뷰·실시간 지표) / 시나리오 러너 10종 + LLM judge + pairwise
  - `src/lib/playground/llm.ts` — 프로바이더 라우팅: `claude-*`→Anthropic SDK, `openrouter/*`→OpenRouter, 그 외 OpenAI. Claude 거절은 폴백 없이 표면화(벤치 무결성)
  - env: `PLAYGROUND_{OPENAI,ANTHROPIC,OPENROUTER}_API_KEY`(없으면 기존 키 폴백) · `PLAYGROUND_MODELS` · `PLAYGROUND_JUDGE_MODEL`(기본 gpt-4o) · `PLAYGROUND_ENABLED=0` 킬스위치. 키 없는 프로바이더 모델은 UI에서 "(키 없음)" 비활성
- `04ca113` (머지커밋, 본커밋 `b65b61b`) — **S1 파리티 배선** = P0 해소
  - `src/lib/chatStack.ts` `buildCompanionStack()` — **유일한 프로드 조립기**. 웹 `/api/session`·모바일 chat/messages·voice 전부 사용. 레이어: base→성격(프리셋/폴리시드, saju는 폴리시드 우선)→외형→runtime→today→USER_MEMORY→엔진v2→빌링. 채널 고유(감정태그·비전·saju 로맨스)는 라우트가 뒤에 덧붙임
  - `src/lib/chatTurns.ts` `writeChatTurn()` — 유일한 쓰기 경로 = ChatLog + 디바운스 memory extraction. **모든 서피스가 기억 축적**
  - Beni 실체화: `ensureBeniPersona()`(beni.ts) — personas 행 id="beni", 소유 시스템유저 "beni-system", `source="beni-core"`(클립 페르소나 source="beni"와 충돌 금지 목적). 레거시 personaId=null 행은 `beniAwareChatLogFilter()`로 계속 읽힘 → **1회 백필 필요**(§4)
  - salience: extraction이 1~5 산출·저장(정렬 유효화) / `lastSurfacedAt` 12h 홀드백(같은 에피소드 연속 재소환 차단, `personaMemory.ts` `EPISODE_RESURFACE_HOURS`)
  - 드리프트 가드: `node --experimental-strip-types src/engine/engine.selfcheck.ts` — 어디든 엔진 인라인 사본 생기면 실패
  - HANDOVER.md §"S1 파리티 배선" 문단에 배포 절차 기록

### alterim-beni master
- `fc8a557` — 어드민 사이드바 "Prompt Playground" 탭(`/admin/playground`): studio `/playground` iframe 임베드 + 사용법 토글 + 새탭 열기. `NEXT_PUBLIC_STUDIO_URL`로 대상 오버라이드(기본 studio.thebeni.ai)

### the-beni (이 레포, 브랜치 `claude/beni-conversation-naturalness-735pmq`)
- `docs/conversation-eq-v1.md` — **마스터 로드맵**: 파리티 감사표, C/W/A 태스크, M/F/E/Q 개선안, 단계(S1~S4), 미결사항. §3 상태 노트에 S1 완료 기록됨
- 이 핸드오프 문서

### 기타
- 사용법 아티팩트: https://claude.ai/code/artifact/3e6c8ac7-d5c9-4f92-a94d-41e27fa3cc7b
- Anthropic API 키 유효성 검증 완료(opus-5 응답 확인). 키 자체는 Vercel env로만 관리 — **레포에 절대 커밋 금지**

## 3. 검증 상태

시뮬레이션 프로드(로컬 MariaDB + `prisma db push` + 프로덕션 `next build`/`next start`)에서 통과:
git 머지 충돌 0 / 백필 마이그레이션(2행 이관·멱등·비어드민 403) / 웹 Beni 저장 200(pre-S1은 FK 500 증발) / **웹 GET=앱 GET 동일 대화** / 음성 턴·답변(크레딧 차감·태그 스트립) / AI 실패 시 502+크레딧 환불 / 스택 내용 11항목(v2 마커·RUNTIME CONTEXT·USER_MEMORY 팩트/에피소드·v1 잔재 0) / 홀드백 실동작(1차 서페이스 후 2차 빌드 제외).
미검증: OpenAI 실호출부(extraction 완주·today_context 생성) — 샌드박스 이그레스 차단 때문. 실패 시 우아한 스킵+커서 미전진(재시도)은 확인됨. 실프로드 배포 후 확인 필요.

## 4. 대기 중인 액션 (사람 손 필요)

1. ⬜ **Vercel(studio-beni) env에 `ANTHROPIC_API_KEY` 추가 + 재배포** — 플레이그라운드 claude 모델 활성화
2. ⬜ **S1 배포 확인 후 백필 1회**: 어드민 로그인 상태로 `POST https://studio.thebeni.ai/api/admin/migrations/beni-chatlog` (멱등). 응답 `{"ok":true,"migrated":N}`. 이거 해야 기존 유저 과거 Beni 대화가 기억 파이프라인에 들어감
3. ⬜ (선택) OpenRouter 가입 → `OPENROUTER_API_KEY` (Gemini/Kimi 비교용)
4. ⬜ (보안) Anthropic 키가 채팅에 평문 노출됐었음 → 여유 될 때 console.anthropic.com에서 로테이트
5. ⬜ 실프로드 스모크: 앱에서 Beni와 4턴+ 대화 → persona_memory에 행 생기는지, 다음 세션에 [USER_MEMORY] 반영되는지

## 5. 미결정 사항 (사장 결정 대기)

- **텍스트챗 모델 확정** (P0 중 유일 미해소, 최대 레버): 플레이그라운드 A/B 후 결정. OpenAI 내 상위 모델이면 `OPENAI_MOBILE_CHAT_MODEL` env만; **Claude로 가려면 프로드 chat/messages 라우트에 llm.ts 프로바이더 라우터 이식 필요(신규 태스크)**
- 포지셔닝: 친구 기본+유저 주도 로맨스(현행) vs 로맨스 전면 vs 생성 시 선택
- 크로스 페르소나 기억(M2) 기본 공유 여부 + Delete memories UX
- 크레딧 단가(현행 12/msg) — 모델 업그레이드 시 흡수/인상
- AI 선발화 무과금 턴 정의 / 연인 스테이지 일반 개방(심사 리스크)

## 6. 다음 태스크 백로그 (우선순위순)

1. **모델 A/B 실행** — 플레이그라운드 시나리오 러너: "우울 토로"+"단답 유저", A=claude-sonnet-5/B=gpt-4o-mini(앱 현행), pairwise 판정 → §5 결정 재료
2. **S2 첫인상**: AI 선발화(서버 greeting turn + Flutter/웹 트리거) · FIRST_MEETING/curiosity 프로드 적용(프롬프트 블록은 `src/engine`에 이미 있음 — chatStack에 조건부 주입 + 첫세션 감지 + curiosity 슬롯 충족 추적 로직이 신규) · OAuth `user.name` seed fact
3. **S3 기억 깊이**: 유저 전역 팩트를 MemoryCore 층으로 승격(크로스 페르소나) · extraction 스키마 확장(감정 패턴·주요 인물·**날짜 있는 이벤트**→푸시 연결) · 롤링 세션 요약(40턴 윈도우 밖 증발 방지) · salience 감쇠/에피소드 병합
4. **S4 관계**: 관계 스테이지(사주 `<relationship>` 일반화) · 이벤트 기반 개인화 푸시(push/engine.ts 존재) · 유저 감정 상태 레이어 · 프로덕션 안티패턴 모니터링
5. **플레이그라운드 고도화**: 시나리오 20~30종 · 런 결과 저장/히스토리(지금은 화면에만) · CI 회귀 자동화 · judge 분산 측정

## 7. 새 세션 부트스트랩 (권장 절차)

1. 레포 붙이기: `the-beni`(이 문서+로드맵), `studio-beni`(main), 필요시 `alterim-beni`·`beni_app_client`
2. 먼저 읽기: 이 문서 → `docs/conversation-eq-v1.md`(the-beni) → studio-beni `HANDOVER.md` §환경변수·§S1
3. 코드 진입점: `src/lib/chatStack.ts` → `src/engine/` → `src/lib/chatTurns.ts` → `app/playground/`

### 지켜야 할 원칙·함정 (이전 세션에서 확립)
- **프로드 무접촉 워크플로**: 대화 로직 변경은 브랜치 → 플레이그라운드/시뮬 프로드 검증 → 사장 컨펌 후 머지. 사장이 명시적으로 "머지해" 하기 전 main/master 푸시 금지
- **엔진 텍스트는 `src/engine/conversationEngineV2.ts`가 유일 소스** — 다른 파일에 복사 금지(selfcheck가 잡음). 프롬프트 개선은 여기+chatStack만 고치면 앱·웹 동시 적용
- Beni invariants: 클립 페르소나는 `source="beni"`(최고령 행 우선), 코어 행은 `source="beni-core"` — 혼동 금지. Persona 슬롯 카운트·목록은 userId 스코프라 beni-system 소유 행은 안 섞임
- Beni today_context는 전 유저 공유(PersonaDailyContext가 personaId+date 유니크) — 언어는 첫 요청자 기준으로 캐시되는 알려진 한계(P1: 언어별 캐시)
- `temperature`는 Claude 최신 모델에서 400 (llm.ts가 이미 생략 처리)
- the-beni는 **public 레포** — 시크릿·내부 수치 커밋 주의. 시스템 프롬프트 전문이 studio-beni(비공개)에 있는 건 의도된 배치
- alterim-beni는 이 세션 중 `yarn install`이 yarn.lock을 건드린 적 있음 — 커밋 전 `git checkout -- yarn.lock` 습관

## 8. 참고 수치

- 모바일 챗 크레딧 12/msg (`MOBILE_CHAT_CREDIT_COST`, 웹 CHAT_CREDIT_COST와 동일 유지 필수)
- 히스토리 윈도우: 프롬프트 40턴 / 로드 200턴
- extraction 디바운스 4턴, 모델 `OPENAI_MEMORY_MODEL`(기본 gpt-4o-mini)
- USER_MEMORY 주입 상한: 팩트 20 / 에피소드 5, 에피소드 신선도 30일, 재서페이스 홀드백 12h
- 엔진 정량 목표(rubric.ts): 질문턴율 20–40% · 이중질문 0 · 평균문장 ≤2 · 길이비 <1 · 금지문구 0
