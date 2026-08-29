# Beni 앱 마이페이지(프로필 탭) v1 요구사항

작성일: 2026-08-29 · 대상: `beni_app_client` (Flutter) · 상태: 초안(리뷰 필요)

## 1. 배경 및 현황

- 앱에는 현재 **하단 탭바가 없다.** 내비게이션은 전부 풀스크린 GoRoute 스택이며, 프로필/마이페이지 화면은 존재하지 않는다.
- `SettingPage`(`/common/settings`)는 라우트만 선언돼 있고 **앱 어디에서도 진입할 수 없는 고아 화면**이다(QA_CHECKLIST에도 명시). 내용물은 앱 버전 1줄 + 히든 개발자 메뉴(버전 10탭)뿐.
- 현재 사실상의 계정 화면은 스튜디오 홈의 **글래스 메뉴 오버레이**(`studio_home_menu_overlay.dart`): 페르소나 목록, 구독 관리, 알림 토글, 로그아웃, 계정 삭제.
- 웹 스튜디오(studio.thebeni.ai)의 설정 시트는 이메일 / 플랜 / 크레딧 잔액 / Buy credit / 로그아웃으로 구성. **크레딧은 앱·웹이 같은 계정 잔액을 공유**하며(`GET /api/mobile/studio/billing`), 크레딧 충전은 웹과 동일하게 "구독자만 가능"(`canBuyCreditPacks`) 정책이다.
- 결제는 이미 **RevenueCat 인앱결제**로 구현돼 있다: 구독 `beni_plus_monthly` / `beni_creator_monthly`(티어 Free/Plus/Creator), 크레딧팩(Boost/Power/Max, 구독자 전용), 구매 복원, Customer Center. → **마이페이지 v1의 결제 요구사항은 대부분 "신규 개발"이 아니라 "기존 화면 연결"이다.**

### 참고한 레퍼런스
- 피그마 `mypage` 캔버스(타 캐릭터챗 앱 설정 플로우 30여 화면): 설정 메인 / 프로필 / 약관 / 고급(계정삭제·연령인증) / 알림 / 뮤트단어 / 언어 / 세이프티센터 / 문의 / 구매·환불 / 재화 구매·거래내역 / 앱 소개 / 시즌패스.
- 이 중 v1에 채택: 설정 메인 구조(섹션형 리스트), 프로필, 알림, 언어, 문의, 구매·복원, 계정삭제 2단 확인. 나머지는 §7 Out of scope.

## 2. 목표 / 비목표

**목표**
1. 하단 탭 3개(홈 · 채팅 · 프로필)를 도입하고, 프로필 탭에 계정·구독·설정을 한 화면으로 모은다.
2. 흩어져 있는 계정 기능(글래스 메뉴의 로그아웃·계정삭제·알림, 고아 상태의 SettingPage, UpgradePage)을 마이페이지로 수렴시킨다.
3. 스토어 심사 필수 요건(계정 삭제 진입점, 구매 복원, 약관/개인정보 링크)을 발견 가능한 위치에 노출한다.

**비목표(v1)**
- 프로필 편집(닉네임/생일/성별) — 서버에 프로필 수정 API가 없음. §6 참고.
- 크레딧 거래내역 화면 — 서버에 원장(ledger) API가 없음. RevenueCat Customer Center로 대체.
- 다크모드, 뮤트단어, 세이프티센터, 연령인증, 시즌패스.

## 3. 정보 구조(IA)

전체 앱 IA(4탭: 홈 탐색 / 채팅 / ⊕ 만들기 / 프로필)는 `docs/app-ia-v1.md` 참고. 이 문서는 프로필 탭 내부만 다룬다.

```
하단 탭바 (아이콘 4슬롯, 신규 — 상세는 app-ia-v1.md)
├─ 홈    탐색(디스커버리) 피드
├─ 채팅  대화 리스트 → 대화 화면(현행 StudioHome)
├─ ⊕     만들기 액션(생성 위저드 모달, 탭 아님)
└─ 프로필 = 마이페이지 (신규)
   ├─ 프로필 카드 ──────→ 프로필 상세 (읽기 전용)
   ├─ 플랜·크레딧 카드 ──→ UpgradePage(기존) / Customer Center(기존)
   ├─ 앱 설정: 알림 · 언어
   ├─ 지원: 문의하기 · 구매 복원 · 이용약관 · 개인정보처리방침 · 앱 버전
   └─ 로그아웃 · 계정 삭제(2단 확인)
```

## 4. 기능 요구사항

우선순위: **P0** = v1 출시 필수 / **P1** = v1 포함 권장 / **P2** = v1.x

### 4.1 내비게이션 셸 (신규)

| ID | 요구사항 | 우선순위 | 구현 메모 |
|---|---|---|---|
| NAV-1 | 하단 탭바 아이콘 4슬롯(홈/채팅/⊕/프로필) 도입. 탭 3개는 `StatefulShellRoute.indexedStack`(상태 유지), ⊕는 인덱스 없는 액션 버튼(생성 위저드 모달) | P0 | `StudioHomeRoute`/`StudioLandingRoute`는 한 캔버스 위 커스텀 페이드 전환(`_studioHandoffPage`)이므로 셸 래핑 시 전환 애니메이션 회귀 테스트 필요. 상세는 `app-ia-v1.md` |
| NAV-2 | 탭 전환이 진행 중인 음성/영상 통화를 끊지 않아야 함 | P0 | `StudioVoiceSessionHost`가 라우터 상위에 있어 기본 충족 — 확인만 |
| NAV-3 | 통화(풀스크린) 중에는 탭바 숨김 | P1 | |

### 4.2 마이페이지 메인

| ID | 요구사항 | 우선순위 | 데이터/재사용 |
|---|---|---|---|
| MY-1 | 프로필 카드: 아바타, 이름, 이메일, 로그인 수단 배지(Google/Apple/Email) | P0 | `AuthState.user`(`AuthenticatedUser{id,email,name,image}`), `AppPersonaImage` |
| MY-2 | 플랜·크레딧 카드: 현재 플랜 라벨, 크레딧 잔액(천 단위 콤마·tabular figures), 갱신일(`currentPeriodEnd`), 해지 예약(`canceledAt`) 표시 | P0 | `SubscriptionCubit.state.billing`(`GET /api/mobile/studio/billing`), `_formatThousands` |
| MY-3 | [업그레이드] CTA → 기존 `UpgradePage.show()` (플랜 구매 + 크레딧팩) | P0 | 기존 화면 그대로 |
| MY-4 | 크레딧 충전 CTA: `canBuyCreditPacks == false`(무료 사용자)면 "업그레이드하고 충전 잠금 해제" 문구로 대체 — 웹과 동일 정책 | P0 | `BillingSummary.canBuyCreditPacks` |
| MY-5 | 결제 이슈 배너: `hasBillingIssue == true`면 카드 상단에 경고 + 스토어 결제수단 안내 | P1 | `BillingSummary.hasBillingIssue` |
| MY-6 | 구독 관리 행: 스토어 구독(`isStoreManaged`)이면 RevenueCat Customer Center 시트, 웹(Stripe) 구독이면 "웹에서 관리" 안내 | P0 | `SubscriptionCubit.openCustomerCenter()`, `provider` 필드 |
| MY-7 | 화면 진입 시 billing 새로고침, pull-to-refresh 지원 | P1 | `refreshBilling()` |
| MY-8 | 미로그인/세션 만료 시 이 탭은 로그인 유도 화면 | P0 | `AuthState` `Option.none` |

### 4.3 프로필 상세 (읽기 전용)

| ID | 요구사항 | 우선순위 | 메모 |
|---|---|---|---|
| PF-1 | 이름, 이메일, 로그인 수단 표시 (수정 불가) | P0 | 서버에 PATCH 없음. 필드 우측 chevron 없이 평문 |
| PF-2 | 프로필 편집(닉네임 등)은 서버 API 추가 후 v1.x | P2 | §6 백엔드 요청 |

### 4.4 알림 설정

| ID | 요구사항 | 우선순위 | 메모 |
|---|---|---|---|
| NT-1 | 알림 토글(기존 로직 이전): 표시값 = 앱 내 선호 AND OS 권한. permanentlyDenied면 시스템 설정 이동 다이얼로그 | P0 | `StudioNotificationSettingCubit` + `AppSwitch`, `resumed` 시 `refreshPermission()` — 글래스 메뉴의 `_NotificationSettingRow` 로직 그대로 |
| NT-2 | 알림 유형 세분화(공지/부재중 메시지 등) | P2 | 레퍼런스 35A 대응, 서버 지원 필요 |

### 4.5 언어 설정

| ID | 요구사항 | 우선순위 | 메모 |
|---|---|---|---|
| LG-1 | 앱 UI 언어 선택: 시스템 기본 / 한국어 / English | P1 | **현재 i18n이 전무**(하드코딩 영어). `flutter_localizations` + 문자열 추출 선행 필요 — 이 항목이 v1에서 가장 공수 큰 신규 작업 |
| LG-2 | 캐릭터 대화 언어(15개, 페르소나별 기존 기능)와 혼동하지 않도록 문구 구분: "앱 표시 언어" | P1 | `StudioPersonaLanguage`와 별개 |

### 4.6 지원

| ID | 요구사항 | 우선순위 | 메모 |
|---|---|---|---|
| SP-1 | 문의하기: 주제 선택 + 내용 입력 → 접수 완료 화면 (레퍼런스 39A/B) | P1 | 서버에 문의 API 없음 → v1은 `url_launcher`로 `mailto:support@thebeni.ai`(주소 확정 필요) 폴백 가능. 인앱 폼은 백엔드 협의 |
| SP-2 | 구매 복원: 성공/실패 피드백 포함 | P0 | `SubscriptionCubit.restore()`, `UpgradeLegalFooter`의 기존 액션 이전 |
| SP-3 | 이용약관 / 개인정보처리방침 외부 브라우저 열기 | P0 | `LegalLinks`(bit.ly TOS/Privacy), 실패 시 `AppMessage` danger |
| SP-4 | 앱 버전 표시 + 기존 히든 개발자 메뉴(10탭 → API 서버 전환) 유지 | P0 | `SettingBloc` 병합. SettingPage는 마이페이지로 흡수 후 라우트 정리 |

### 4.7 계정

| ID | 요구사항 | 우선순위 | 메모 |
|---|---|---|---|
| AC-1 | 로그아웃: 확인 다이얼로그 → 세션/푸시토큰/RevenueCat identity 정리 → 로그인 화면 | P0 | `AuthSessionExitBuilder.requestSignOut`, 기존 플로우 그대로 |
| AC-2 | 계정 삭제: 진입점 상시 노출(Apple 심사 요건) + 2단 확인("되돌릴 수 없음" 경고, 기존 카피 재사용). 레퍼런스의 DELETE 타이핑 확인은 v1 미채택 | P0 | `requestAccountDeletion` + `AppConfirmDialog(isDestructive: true)` |
| AC-3 | 활성 구독 보유자가 삭제 시도 시: 구독은 스토어에서 별도 해지해야 함 안내 | P1 | 레퍼런스 33B 카피 참고 |

## 5. 결제 정책 (확정 사항)

- **판매는 전부 인앱결제(RevenueCat)** — 기존 구현 유지. 웹 결제 유도 문구/링크는 iOS 심사 리스크로 넣지 않는다.
- 크레딧은 **앱·웹 공용 잔액**. 마이페이지에는 잔액 하나만 표시하고 출처(웹 충전분 등) 구분하지 않음.
- 크레딧팩 구매는 **구독자 전용**(서버 `canBuyCreditPacks`) — 무료 사용자에게는 업그레이드 유도.
- 구매 직후 크레딧은 웹훅으로 수 초 지연 적립 → 기존 `_settleWithServer()` 재폴링 활용, 마이페이지 복귀 시 잔액 갱신.
- Android: RevenueCat Google 키가 비어 있어 **릴리즈에서 결제 불가 상태** — v1 출시 전 반드시 채울 것.

## 6. 백엔드 요청 사항

| 항목 | 필요 시점 | 내용 |
|---|---|---|
| 프로필 수정 API | v1.x | `PATCH /api/mobile/auth/me` (닉네임, 아바타 업로드). `AuthenticatedUser` 필드 확장(닉네임 등) |
| 문의 접수 API | v1(SP-1 인앱 폼으로 갈 경우) | 주제/본문/답장 이메일. 없으면 mailto 폴백 |
| 크레딧 거래내역 API | v2 | 획득/사용 원장 (레퍼런스 42A~C 대응) |
| 알림 유형별 설정 | v2 | 푸시 카테고리 구독 상태 저장 |

## 7. Out of scope (v1)

거래내역 화면, 프로필 편집, 다크모드, 뮤트단어(36), 세이프티센터(38), 연령인증(34), 앱 소개(43), 시즌패스 페이월(44), 알림 유형 세분화(35 일부), 커뮤니티/블로그 링크.

## 8. 미결 사항 (Open Questions)

1. 문의 채널: 인앱 폼(백엔드 필요) vs mailto vs 외부 채널(Discord 등)? 지원 이메일 주소 확정 필요.
2. 언어 설정 LG-1의 i18n 공수(전체 문자열 추출)가 v1 일정에 안 맞으면 P2로 강등할지.
3. 탭 2번(채팅)의 정확한 정의: StudioHome 채팅 모드 직행인지, 대화(페르소나) 리스트인지 — 홈과의 역할 분담.
4. `SettingPage` 라우트(`/common/settings`) 폐기 여부(마이페이지 흡수 후).

## 9. 수용 기준 (요약)

- [ ] 하단 탭 3개가 모든 주요 화면에서 동작하고, 탭 전환 시 통화가 유지된다.
- [ ] 무료 사용자: 플랜 "Free", 충전 CTA 대신 업그레이드 유도 노출. 구독자: 잔액·갱신일·충전 CTA 노출.
- [ ] 구매 복원, 약관/개인정보, 계정 삭제가 마이페이지에서 2탭 이내로 도달 가능.
- [ ] 로그아웃/계정삭제 후 로그인 화면으로 이동하며 로컬 세션·푸시 토큰·RevenueCat identity가 정리된다.
- [ ] 마이페이지 재진입/포그라운드 복귀 시 크레딧 잔액이 웹 스튜디오와 일치한다.
