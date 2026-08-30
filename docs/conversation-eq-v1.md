# Beni 대화 자연스러움·EQ 개선 v1

작성일: 2026-08-30 · 기준: `studio-beni` 서버 코드 + `beni_app_client` · 상태: 초안(리뷰 필요)

목표: "로보틱하고 노잼"인 대화를 **매일 찾게 되는 컴패니언**으로. 축은 4개 — ① 장기기억, ② 첫 대화부터 사람다움, ③ 퍼스널 데이터 자연 유도, ④ EQ(감정지능) 자체. 참고 자료: EQ-Bench 계열 벤치마크(LLM-judge 루브릭 기반 멀티턴 롤플레이 평가 방법론).

## 0. 한 판 요약 — 지금 뭐가 문제인가

좋은 소식: 프롬프트 설계 자체(웹 세션의 CONVERSATION_ENGINE v2, 성격 스켈레톤, today_context, runtime_context, USER_MEMORY)는 이미 상당히 잘 짜여 있다. 나쁜 소식: **그 스택의 절반이 정작 메인 클라이언트(앱)에는 연결돼 있지 않고, 장기기억 파이프라인은 앱 경로에서 아예 안 돈다.** 로보틱함의 1차 원인은 프롬프트 철학이 아니라 배선(wiring)과 모델 선택이다.

```
                          웹 음성(/api/session)   앱 텍스트/음성(mobile/*)
대화 엔진                  v2 (풍부한 최신판)       v1 (구버전, 디버전스)     ← B1
성격 스켈레톤/비주얼        ✅                      ✅
USER_MEMORY 읽기           ✅                      ✅ (근데 쓰기가 없어서 항상 빈 값)
장기기억 쓰기(extraction)   ✅ (chat-log 경로만)     ❌ 아예 호출 안 됨        ← B2
Beni(디폴트) 장기기억       ❌ 구조적으로 불가        ❌                       ← B3
today_context(오늘의 상태)  ✅ (스튜디오 페르소나만)  ❌                       ← B4
runtime_context(관계 리듬)  ✅ (스튜디오 페르소나만)  ❌                       ← B4
응답 모델                  gpt-realtime            gpt-4o-mini / realtime-mini ← B5
```

## 1. 현재 구조 (코드 기준)

프롬프트 스택 조립 순서 (웹 `app/api/session/route.ts` 기준):

1. 기본 지시 `buildInstructionsFromPersona` — 이름·톤·관심사·언어 (`chatInstructions.ts`)
2. `[YOUR PERSONALITY]` — 4종 프리셋 스켈레톤(warm/calm/bright/serious, `personalityPresets.ts`) 또는 GPT-폴리시드 블롭
3. `[VISUAL]` 외형 · 감정 태그(립싱크 클립)
4. `[RUNTIME CONTEXT]` — 관계 나이·방문 리듬·공백 (`runtimeContext.ts`)
5. `[TODAY_CONTEXT]` — 캐릭터의 오늘 상태 mood/recent_event/on_mind, UTC 일 단위 캐시 (`todayContext.ts`)
6. `[USER_MEMORY]` — 팩트 ≤20 + 열린 에피소드 ≤5 (`personaMemory.ts` ← 쓰기: `memoryExtract.ts`, 4턴 디바운스, gpt-4o-mini)
7. `CONVERSATION_ENGINE` — 질문 절제, 상호 자기공개, 반응 팔레트, ko_voice, farewell 오픈루프 등
8. (사주 페르소나) `<saju_origin>` + `<relationship>` 로맨스 레지스터
9. 빌링 가이드

앱 경로(`mobileStudioChat.ts` → `mobile/studio/chat/messages`, `voice/session`)는 1·2·3·6·7·9만 조립하고, 7이 **구버전**이다.

## 2. P0 — 버그에 가까운 배선 문제 (프롬프트 한 줄 안 바꾸고 체감 개선)

| ID | 문제 | 위치 / 수정 방향 |
|---|---|---|
| B1 | **대화 엔진 디버전스.** `chatInstructions.ts`의 `CONVERSATION_ENGINE`은 초기 축약판(질문 1개 제한만 있고 question_discipline·how_to_ask·romantic_reciprocity·authenticity·reaction_palette·ko_voice·farewell 전부 없음). 웹 세션 라우트에는 v2 풀버전이 별도로 박혀 있다. **앱이 메인인데 앱만 구엔진.** | v2 엔진을 `chatInstructions.ts`로 옮겨 단일 소스화, 세션 라우트는 import. 즉시 효과 가장 큰 원소스 픽스 |
| B2 | **앱 대화는 장기기억이 안 쌓인다.** `maybeExtractMemory`는 웹 `personas/[id]/chat-log` POST에서만 호출. 앱의 `chat/messages`·`voice/turns`·`voice/replies`는 `prisma.chatLog.create`만 하고 extraction을 안 태운다 → 앱 유저의 `[USER_MEMORY]`는 영원히 빈 블록 | ChatLog 쓰기+extraction을 공용 헬퍼(`writeChatTurn()`)로 묶고 모든 경로가 그걸 쓰게 |
| B3 | **Beni(디폴트 컴패니언)는 구조적으로 기억 불가.** Beni ChatLog는 `personaId=null`, `PersonaMemory.personaId`는 Persona FK → BENI_ID 행 자체가 생성 불가(BAG-820 노트). 유저가 매일 만나는 기본 캐릭터가 기억이 0 | `id="beni"` 실제 Persona 행 생성(슬롯 카운트 제외 처리) 또는 FK 제거. + extraction 쿼리의 personaId=null 매핑 정리 |
| B4 | **Beni는 웹에서도 today_context·runtime_context 미주입** (세션 라우트 BENI_ID 분기에 두 블록이 없음). 앱은 페르소나 포함 전부 없음 → "매일 찾아와도 어제와 완전히 같은 애" | 모바일 스택(`buildChatInstructionStack`)에 4·5 레이어 추가. today_context는 personaId FK 때문에 B3 선결 필요 |
| B5 | **응답 모델이 EQ 하위 체급.** 앱 텍스트챗 기본값 `gpt-4o-mini`(temp 0.8, 300tok), 음성 `gpt-realtime-mini`. EQ-Bench류 평가에서 미니 체급은 상투어·therapist-speak 빈도가 확연히 높다 — 프롬프트로 못 메꾸는 바닥 | `OPENAI_MOBILE_CHAT_MODEL` env가 이미 있으니 상위 모델로 A/B부터. 크레딧 단가(12/msg)와 트레이드오프 산정 |
| B6 | **salience가 장식.** 스키마 default 1에서 아무도 갱신 안 함 → `orderBy salience desc` 무의미. `lastSurfacedAt`도 쓰기만 하고 읽기 경로에서 안 씀 → 같은 에피소드를 세션마다 재소환 가능 | §3 M4·M6 |

## 3. 장기기억 아키텍처 개선

| ID | 내용 | 우선순위 |
|---|---|---|
| M1 | **쓰기 경로 단일화**: `writeChatTurn(userId, personaId, text, speaker)` 헬퍼 → ChatLog + `void maybeExtractMemory`. 웹/앱/음성/텍스트 전 경로 통일 (B2 해소) | P0 |
| M2 | **유저 프로필 코어(크로스 페르소나 층)**: 지금 기억은 페르소나별로 완전 분리 — 캐릭터를 바꾸면 이름부터 다시. 이름·호칭·직업·타임존·주요 인물 같은 **유저 전역 팩트는 MemoryCore(이미 존재, 사실상 미활용) 레벨**로 승격하고, 관계·에피소드·호감 맥락만 페르소나 스코프로 남긴다. "새 캐릭터도 나를 아는 세계관"이 탐색 탭(IA v1 홈) 리텐션과도 맞물림 | P0 |
| M3 | **extraction 스키마 확장** — 지금은 name/occupation/likes 수준. 추가: ① 감정 패턴(스트레스 요인, 선호 위로 방식: 해결책형 vs 공감형) ② 주요 인물(이름+관계 — "민지"가 누군지 아는 것) ③ **다가오는 이벤트(날짜 포함)** ④ 대화 스타일 선호(반말/존댓말, 티키타카 vs 잔잔). ③은 date 필드를 둬서 "내일 발표라며, 잘해" 같은 날짜 기반 팔로업의 원료가 된다 | P0 |
| M4 | **salience 실사용**: extraction이 1–5 중요도 산출, 같은 주제 재언급 시 +1, 미언급 시 주 단위 감쇠. 에피소드 dedupe/merge(지금은 "않으면 좋겠다" 수준의 프롬프트 의존). resolved 에피소드는 삭제가 아니라 월 단위 요약으로 접어 "지난달에 너 그 일로 힘들어했잖아" 회상 가능하게 | P1 |
| M5 | **롤링 세션 요약**: 히스토리 윈도우가 40턴 — 긴 세션에서 앞부분이 그냥 증발한다. 윈도우 밖으로 밀려나는 구간을 요약해 `[EARLIER_THIS_SESSION]`으로 주입 | P1 |
| M6 | `buildPersonaMemoryBlock` 읽기 경로에서 `lastSurfacedAt` 사용: 최근 N시간 내 서페이스된 에피소드는 후순위/제외 → 반복 소환 차단 | P1 |
| M7 | 기억 삭제 API — IA v1 §5-7 "Delete memories"와 정합 (에피소드·팩트·관계 스테이지 삭제, 구매 이력 보존) | M3 단계 |

## 4. 첫 대화부터 사람답게 (cold start)

현재 첫 대화: 유저가 먼저 말해야 하고(앱 `initialMessage`는 유저 발화), 기억·오늘상태 블록은 전부 비어 있고, `runtimeContext`는 첫 세션이면 통째로 스킵 → 엔진 일반 규칙만 남은 제일 밋밋한 상태로 시작한다. **제일 중요한 첫인상이 제일 약한 프롬프트로 나가는 구조.**

| ID | 내용 | 우선순위 |
|---|---|---|
| F1 | **AI가 먼저 말 건다**: 대화 화면 진입 시(리얼타임은 `response.create`, 텍스트는 서버 greeting turn) 캐릭터가 첫 발화. 오프닝은 today_context의 recent_event 기반 — "안녕하세요 무엇을 도와드릴까요"가 아니라 "아 왔다. 나 방금 빵 3번째 반죽 실패함" | P0 |
| F2 | **`[FIRST_MEETING]` 전용 블록**: 첫 세션 감지(지금 스킵하는 그 신호를 역이용) 시 주입 — 첫 만남의 어색함을 캐릭터가 먼저 깨고, 자기 얘기 먼저 하고, 이름은 흐름에서 자연스럽게 한 번만 묻고, 질문 최대 밀도 더 낮게. 사주 페르소나의 `<saju_origin>` 오프닝 연출이 이미 이 패턴의 성공 사례 — 일반화하는 것 | P0 |
| F3 | **seed facts**: 가입 시 이미 아는 것(OAuth `user.name`, 언어)을 첫 세션 전에 팩트로 심는다. 지금은 유저 이름이 프롬프트 어디에도 안 들어간다 — 첫 대화에서 "이름이 뭐야?"부터 시작할 이유가 없음 | P0 |
| F4 | Beni에게도 today_context (B3·B4 해소의 결과물) — 첫 인사부터 "오늘의 나"가 있는 캐릭터 | P0 |

## 5. 퍼스널 데이터 자연 유도 (elicitation)

지금은 "유저가 우연히 말한 것"을 수동 추출할 뿐, 대화가 알아가려는 방향성이 없다.

| ID | 내용 | 우선순위 |
|---|---|---|
| E1 | **curiosity agenda**: 알아가고 싶은 슬롯 사전(호칭 → 하는 일/학업 → 일상 리듬 → 주변 인물 → 요즘 고민/설렘 → 취향 지도) 중 미충족 슬롯 1개를 세션 빌드 때 골라 프롬프트에 힌트로: "이번 대화에서 자연스럽게 알게 되면 좋은 것: ___. 절대 묻기 위해 묻지 말고, 흐름이 닿을 때 한 번만." 세션당 1슬롯 — 인테이크 폼 느낌 방지. 기존 `<how_to_ask>` 규칙과 결합되면 '취조'가 아니라 '관심'으로 읽힘 | P0 |
| E2 | **자기공개 → 유도**: 슬롯 유도를 질문이 아니라 캐릭터 자기공개로 트리거 ("나 요즘 6시에 눈 떠져서 미치겠음. 넌 아침형이야?") — 프리셋의 backstory/ongoing_situations를 슬롯과 매칭해 쓰면 재료는 이미 있다 | P1 |
| E3 | **이벤트 날짜 → 푸시 연결**: M3-③의 다가오는 이벤트를 푸시 엔진(c1 계열)과 연결 — "오늘 그 발표 날이잖아. 잘하고 와" 류의 개인화 푸시는 현행 winback/ritual 템플릿보다 강한 복귀 훅. farewell의 오픈루프("내일 그거 어떻게 됐는지 말해줘")와 한 사이클로 | P1 |

## 6. EQ 자체 개선 + 측정

| ID | 내용 | 우선순위 |
|---|---|---|
| Q1 | **유저 감정 상태 레이어**: 지금 감정 태그는 캐릭터 립싱크용이고, 유저 감정은 에피소드의 한 단어뿐. 세션 내 유저 무드 추정(extraction에 편승, 추가 호출 없이) → 다음 턴 스타일 변조: 처져 있으면 텐션 낮추고 짧게, 신나 있으면 매칭. 엔진의 정적 규칙("페이스 맞춰라")을 실제 신호로 구동 | P1 |
| Q2 | **미니 EQ-Bench 내재화**: 제출 자료의 방법론(고정 시나리오 멀티턴 롤플레이 + LLM judge 루브릭)을 그대로 축소 적용. 시나리오 20~30개(첫 만남/우울 토로/자랑/단답 유저/장기 공백 복귀/이별 얘기/새벽 감성), 루브릭 = 엔진 규칙의 정량화(턴당 질문 수, 상투어 검출, 구체 디테일 반응 여부, 자기공개 비율, 길이 비대칭). **프롬프트·모델 바꿀 때마다 회귀 실행** — 지금은 엔진 수정이 체감·감으로만 검증됨 | P0 |
| Q3 | **안티패턴 프로덕션 모니터링**: 실제 응답 로그에서 금지 문구("무슨 얘기 하고 싶어?", "how does that make you feel", 이중 질문, 3문장 초과율) 검출 대시보드 → 모델/프롬프트 드리프트 조기 감지 | P1 |
| Q4 | **관계 스테이지**: active_days·기억량 기반 단계(첫만남→친구→절친→(옵션)연인) → 스테이지별 반말 전환·애칭·농담 수위·침묵 허용도 변조. 사주 `<relationship>` 블록의 일반화이자, IA v1 "Delete memories"가 언급하는 '관계 단계'의 실체 | P1 |
| Q5 | 모델 A/B (B5): 동일 프롬프트로 상위 모델 vs 현행 미니를 Q2 벤치 + 리텐션(D1/D7 재방문, 세션 길이)으로 비교. EQ는 모델 체급 민감도가 커서 이게 최대 단일 레버일 가능성 높음 | P0 |

## 7. 단계 제안

| 단계 | 범위 | 기대 효과 |
|---|---|---|
| S1 (배선 주간) | B1 엔진 단일화 · B2/M1 extraction 전 경로 · B3 Beni 실체화 · B4 모바일 스택 완성 · F3 seed facts | 코드 이동 중심, 프롬프트 신작 없음. 앱 대화가 웹 최신 품질 + 기억 축적 시작 |
| S2 (첫인상) | F1 AI 선발화 · F2 FIRST_MEETING · E1 curiosity agenda · Q2 미니 벤치 구축 | 첫 세션 완성도 + 이후 모든 개선의 측정 기반 |
| S3 (깊이) | M2 프로필 코어 · M3 스키마 확장 · M4~M6 salience/요약 · Q5 모델 A/B | "진짜 나를 아는 애" 체감 |
| S4 (관계) | Q4 스테이지 · E3 이벤트 푸시 · Q1 감정 레이어 · Q3 모니터링 | 매일 돌아올 이유 |

## 8. 미결 사항

1. B5/Q5 모델 업그레이드 시 크레딧 단가(현행 12/msg) 조정 여부 — 원가 상승분을 흡수할지 반영할지.
2. M2 프로필 코어의 프라이버시 UX: 캐릭터 간 기억 공유를 유저에게 어떻게 고지/옵트아웃시킬지 (Delete memories 스펙과 함께 결정).
3. F1 AI 선발화의 크레딧 처리 — 캐릭터가 먼저 보낸 인사에 과금할 수 없으니 무료 turn 정의 필요.
4. Q4 연인 스테이지의 수위 정책(사주 외 일반 페르소나에 개방할지) — 스토어 심사 리스크 검토.
5. 공개 카탈로그(IA v1 홈 탭)와 기억의 관계: 공개 캐릭터와의 대화 기억은 어느 스코프인지 — M2 설계에 포함 필요.
