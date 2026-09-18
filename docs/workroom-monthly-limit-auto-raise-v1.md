# Beni Workroom 월 한도 자동 증액 v1

작성일: 2026-09-18 · 대상: `beni-workroom` (Next.js + Supabase, https://beni-workroom.vercel.app) · 상태: 구현 완료(브랜치 `claude/benny-workroom-limit-auto-mc8o1f`), 프로덕션 적용 대기

`docs/BENI-WORKROOM-GUIDE.md`(beni-workroom 저장소) §7 "돈"의 월 상한 규칙을 바꾸는 변경. 이 문서는 무엇을·왜·어떻게 바꿨는지와 배포 절차, 남은 리스크를 적는다.

## 1. 배경

- 워크룸의 돈 규칙은 세 겹이다: 월 한도(`budget_settings.month_limit`, $100), 실행당 예약(`perrun_limit`, $10), 미션당 상한(`team_missions.budget_limit_usd`, 제품 30 / 버그 15 / 마케팅 5).
- 월 한도는 **하드캡이 세 곳에 박혀 있었다**: DB CHECK(`month_limit <= 100`), `PATCH /api/budget`(100 초과 거부), 예산 팝오버(`max=100`, "월 한도는 $100를 초과할 수 없습니다").
- 실행 예약 함수 `reserve_run_cost`는 `고정비 + 안전 예비금 + 이번 달 정산액 + 미정산 예약 + 요청액 > month_limit`이면 `monthly_cap_exceeded`로 예약을 거부한다. 그러면 미션은 "실행 착수 실패"로 막히고, 가이드 §10은 "장부 확인, 필요하면 상한/보정"이라고만 적혀 있었다. UI로는 $100 위로 못 올리니 사실상 DB를 직접 고치는 수동 작업이었다.
- 예약은 실제 비용의 약 6배로 보수적으로 잡히기 때문에(리뷰 2026-09-13 §4-4) 실제 지출보다 훨씬 이른 시점에 이 벽에 닿는다.

**결정(2026-09-18, PM):** 올릴 리밋은 **월 한도**, 규칙은 **상한 없이(월 한도 여유 안에서 필요한 만큼) 자동 증액**, 코드는 `beni-workroom`, 문서는 이 저장소.

## 2. 동작 규칙

용어
- **기본 한도** = `budget_settings.month_limit` (사람이 정하는 값, 자동 증액이 건드리지 않음)
- **이번 달 증액분** = `budget_auto_raises`에서 이번 달(UTC) 행의 합
- **유효 한도** = 기본 한도 + 이번 달 증액분. 예약 검사는 이 값으로 한다

규칙
| # | 규칙 | 구현 위치 |
|---|---|---|
| R1 | 실행 예약 시 `고정비 + 안전 예비금 + 이번 달 정산액 + 미정산 예약 + 요청액 > 유효 한도`이면, 자동 증액이 켜져 있을 때 한도를 올리고 예약을 진행한다 | `reserve_run_cost` (마이그레이션 018) |
| R2 | 증액 폭 = 부족분을 **증액 단위**(기본 $10)의 배수로 올림. 예: 부족 $7 → +$10 | 같은 함수 |
| R3 | **증액 상한**이 설정돼 있으면 상한까지만 올린다. 상한까지 올려도 이번 예약을 못 덮으면 **증액 없이** 거부한다(부분 증액 없음) | 같은 함수 |
| R4 | 자동 증액이 꺼져 있으면 이전과 똑같이 `monthly_cap_exceeded`로 거부한다 | 같은 함수 |
| R5 | 증액은 항상 기록된다: `budget_auto_raises` 행(append-only, 월·금액·전후 한도·run/task·근거 JSON) + `decisions` 행 `month_limit_auto_raised`(run에 바인딩) | 같은 함수 |
| R6 | 증액분은 **그 달(UTC)에만** 적용된다. 다음 달 1일에는 기본 한도로 돌아간다 | `budget_month_auto_raised()` |
| R7 | 같은 run의 예약 재시도(idempotent replay)는 다시 증액하지 않는다 | 기존 예약 행 반환 |
| R8 | 증액은 예약과 같은 트랜잭션·같은 owner 잠금 안에서 일어난다. 예약이 실패하면 증액도 남지 않고, 동시 예약 두 개가 같은 부족분을 두 번 올리지 않는다 | 기존 `pg_advisory_xact_lock` |
| R9 | 기본값: 자동 증액 **켬**, 증액 단위 **$10**, 증액 상한 **없음**. 기본 한도의 $100 캡은 DB·API·UI 세 곳 모두 제거 | 018 + `lib/api.ts` + `components/workroom.tsx` |

변하지 않는 것
- 실행당 예약 $10(`perrun_limit`), 미션당 상한(`budget_limit_usd`), 동시 실행 2, Beno 브릿지 한도(호출 6·도구 10·$2).
- 미션 잔여 예산 부족(`team_mission_budget_insufficient`)은 이번 범위 밖 — 여전히 미션 상한을 올리고 재시도해야 한다(§8).

## 3. 사용자에게 보이는 것

- **개별 작업실(/) 예산 팝오버**: "월 한도 · 기본 / 이번 달 자동 증액 / 월 한도 · 적용 중" 3줄 표시. 입력: 월 한도(기본, $100 제한 없음), 실행당 한도, 체크박스 "실행 예약이 월 한도를 넘으면 자동 증액", 증액 단위, 증액 상한(비우면 없음). 상한 < 월 한도면 저장 버튼 비활성.
- **결정 기록(개별 작업실)**: `월 한도 자동 증액 · $100.00 → $110.00 · 예약 필요액 $107.00`, `예산 설정 변경 · … · 자동 증액 켬 · 증액 단위 $10.00 · 증액 상한 없음`.
- **팀 룸(/team)**: 대시보드 "이번 달 사용 X / 유효 한도"와 "월 예산 (자동 증액 +$N)", 미션 예산 카드에 "이번 달 자동 증액 +$N (기본 $100)" 행, 미션 대화에 워크룸 시스템 메시지 "월 한도 자동 증액 $100.00 → $110.00 (예약 필요액 …, 기본 한도 …, 상한 없음)".
- **Slack `#beni-alerts`**: `@PM 월 한도 자동 증액: $100.00 → $110.00 (+$10.00, 이번 달 필요액 $107.00, 기본 한도 $100.00, 상한 없음) *미션 제목*` + 팀 룸 링크. run 하나당 한 번(디스패치 CAS를 이긴 호출만 보냄).

## 4. 데이터·API 변경

DB (`supabase/migrations/202609100018_month_limit_auto_raise.sql`)
- `budget_settings`: `month_limit <= 100` CHECK 제거 → `month_limit > 0`만 유지. 컬럼 추가 `month_limit_auto_raise boolean default true`, `month_limit_raise_step numeric default 10 (> 0)`, `month_limit_ceiling numeric null (null 또는 >= month_limit)`.
- 신규 테이블 `budget_auto_raises`(owner_id, month, amount, limit_before, limit_after, run_id, task_id, reason, evidence, created_by, created_at). RLS: 소유자 읽기, service_role 전체. update/delete는 트리거로 거부(append-only, `budget_adjustments`와 같은 방식).
- 신규 함수 `budget_month_auto_raised(owner, month default 이번 달)`.
- `budget_snapshot` 재정의(반환 컬럼 추가라 drop 후 create, 권한 동일): `month_limit_auto_raise`, `month_limit_raise_step`, `month_limit_ceiling`, `month_limit_auto_raised`, `month_limit_effective`.
- `reserve_run_cost` 재정의: 0016 본문 + §2 규칙. `start_task_run`(0014)은 그대로 이 함수를 호출하므로 팀 단계·개별 작업 디스패치 경로가 모두 자동으로 탄다.

API
- `PATCH /api/budget` body: `month_limit`(> 0, $100 제한 없음), `perrun_limit`, 선택 `month_limit_auto_raise`(boolean), `month_limit_raise_step`(> 0), `month_limit_ceiling`(null = 없음, 숫자면 `>= month_limit`). 생략한 정책 필드는 저장값 유지. 응답 `budget`에 위 5개 필드 추가(`GET /api/workroom`, `GET /api/team/workspace`도 동일).

앱 코드
- `lib/store.ts` `BudgetView` 필드 추가(컬럼이 없으면 "자동 증액 끔·증액 0"으로 읽음 — DB가 안 하는 정책을 켜져 있다고 보이지 않게).
- `lib/api.ts` `handleBudgetPatch` 검증 교체, `tryDispatchRun`에서 run에 바인딩된 `month_limit_auto_raised` 결정 행을 읽어 Slack 알림(`announceMonthLimitAutoRaise`).
- `lib/team-notify.ts` 알림 종류 `month_limit_auto_raised`, `lib/team-room.ts` 대화 아이템, `components/workroom.tsx` 예산 팝오버·결정 기록 라벨, `components/team-workroom.tsx` 유효 한도 표시, `app/workroom.css` 체크박스 행.

## 5. 검증

| 항목 | 결과 |
|---|---|
| `tests/budget-auto-raise.test.mjs` — PGlite(PostgreSQL 임베디드)에 `auth`/`storage` 스텁을 깔고 **0001~0018 마이그레이션을 순서대로 전부 적용**한 뒤 실제 `reserve_run_cost`/`start_task_run`/`budget_snapshot`으로 12개 시나리오(증액 없음, 단위 배수 증액, 재시도 무증액, 끔, 상한 거부/상한까지만, $100 초과 기본 한도, 월 분리, append-only, 디스패치 경로, 실행당 한도, 권한) | 12/12 통과 |
| `tests/month-limit-notice.test.mjs` — Slack 문구 | 2/2 통과 |
| 기존 `tests/design-resources.test.mjs` | 18/18 통과 |
| `tsc --noEmit` | 통과 |
| `next build` (Next 16.3.4, turbopack) | 통과 |

프로덕션 실측은 아직 없다(§6 절차 뒤 첫 자동 증액 이벤트가 첫 사례).

## 6. 배포 절차

1. **마이그레이션 018 먼저** 적용(Management API, `SUPABASE_ACCESS_TOKEN` 만료 2026-10-11). 코드보다 먼저여야 한다 — 코드만 먼저 나가면 예산 저장이 "컬럼 없음"으로 실패하고 UI는 자동 증액 "끔"으로 보인다.
2. `vercel deploy --prod` (Vercel 프로젝트 beni-workroom).
3. 확인: 개별 작업실 지갑 아이콘 → 예산에 "월 한도 · 적용 중"과 체크박스가 보이는지, `node scripts/owner-api.mjs GET /api/workroom`의 `budget.month_limit_effective`가 있는지.
4. **주의 — 저장소 방향**: `beni-workroom` GitHub 저장소는 로컬 `/Users/chelsea/beni/design-workroom`의 미러라 다른 프로세스가 동기화한다. 이 브랜치를 로컬에 가져와(`git fetch origin claude/benny-workroom-limit-auto-mc8o1f`) 머지한 뒤 배포해야 동기화에 덮어써지지 않는다. 가이드 §9의 "워크룸 코드 변경은 한 세션에서만" 규칙도 그대로.

## 7. 리스크

1. **월 예산 상한이 사실상 없어진다.** 남는 방어선은 실행당 $10, 미션당 상한, 동시 실행 2, AI Gateway 자동 충전($5 미만 시 $25)뿐이다. 한 달 지출을 묶고 싶으면 예산 팝오버에서 **증액 상한**을 설정하면 된다(예: $150). 상한이 없어도 매 증액이 결정 기록·Slack에 남으니 사후 확인은 가능하다.
2. **예약 과다추정(6배)은 그대로다.** 증액이 실제 지출보다 자주 일어날 수 있다. 예약은 정산 때 회수되므로 증액 자체가 돈을 쓰는 건 아니지만, "유효 한도"가 실제보다 커 보일 수 있다. 후속으로 예약 추정치를 실측 평균×2 정도로 낮추는 게 맞다(리뷰 §4-4).
3. 증액 결정은 DB 함수 안에 있어서 Slack 알림은 디스패치 CAS를 이긴 서버 호출이 사후에 읽어 보낸다. 알림 실패는 예약·실행에 영향이 없다(fire-and-forget).
4. `budget_snapshot`을 drop/create했으므로 적용 직후 PostgREST 스키마 캐시가 갱신될 때까지(보통 즉시) `GET /api/workroom`이 잠깐 실패할 수 있다.

## 8. 미결 사항

1. 증액 상한 기본값을 둘지(지금은 없음 — PM 결정 그대로).
2. 미션당 상한 부족(`team_mission_budget_insufficient`)도 같은 방식으로 자동 증액할지. 지금은 여전히 수동이고, 미션 상한을 바꾸는 API도 없다(팀 룸 피드에 `budget_limit_changed` 표시만 있음).
3. 예약 추정치 하향(리스크 2).
