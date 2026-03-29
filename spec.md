# Spec: Reminder Web Application

## 1. 개요

Apple Reminders 앱(macOS/iOS 26 기준)의 핵심 기능과 UI/UX를 웹으로 구현한다.
브라우저에서 리마인더를 생성, 관리, 완료할 수 있는 풀스택 웹 애플리케이션.

> 참고: [Apple Reminders 공식 가이드](https://support.apple.com/en-us/102484) / [macOS Reminders 가이드](https://support.apple.com/guide/reminders/add-or-change-reminders-remndc729e28/mac)

## 2. 기술 스택

| 구분 | 기술 |
|------|------|
| Backend | Spring Boot 4.0.5, Java 21, Spring Data JPA, H2 (in-memory) |
| Frontend | Next.js (latest), React, TypeScript |
| API 통신 | REST API (JSON) |
| 빌드 | Gradle Kotlin DSL / npm |

---

## 3. 핵심 기능

### 3.1 리마인더 (Reminder)

Apple Reminders에서 제공하는 리마인더의 속성을 웹 버전에 맞게 구현한다.

| 속성 | 설명 | 비고 |
|------|------|------|
| 제목 (Title) | 리마인더 텍스트 (필수) | |
| 메모 (Notes) | 상세 설명 텍스트 | |
| URL | 관련 웹 링크 | |
| 마감일 (Due Date) | 날짜 선택 | 미설정 시 all-day 없음 |
| 마감 시간 (Due Time) | 시간 선택 (선택사항) | 미설정 시 종일 리마인더 |
| 우선순위 (Priority) | None / Low `!` / Medium `!!` / High `!!!` | Apple 동일 표기 |
| 플래그 (Flag) | 중요 표시 토글 | Flagged 스마트 리스트에 표시 |
| 완료 (Completed) | 체크 토글 | 완료 시 completedAt 기록 |
| 리스트 (List) | 소속 리스트 지정 | |
| 하위 작업 (Subtasks) | 부모 리마인더 하위에 중첩 | |
| 태그 (Tags) | `#태그` 형태의 키워드 분류 | 스마트 리스트 필터 조건 |

**범위 외 속성** (웹 버전 미구현):
- 위치 기반 알림 (Arriving/Leaving)
- When Messaging (연락처 기반)
- 이미지/스캔 첨부
- 반복 (Repeat) / 반복 종료 (End Repeat)
- Early Reminder (사전 알림)
- Urgent 마킹 (iOS 26.2+)

### 3.2 리스트 (List)

| 속성 | 설명 |
|------|------|
| 이름 (Name) | 리스트 이름 |
| 색상 (Color) | 12가지 프리셋 색상 중 선택 |
| 아이콘 (Icon) | 아이콘 선택 (프리셋 아이콘 목록) |
| 표시 순서 | 사이드바 내 순서 (드래그앤드롭) |
| 핀 (Pinned) | 상단 고정 (최대 9개, Apple 동일) |

**섹션 (Sections)**:
- 리스트 내부를 섹션으로 구분 (macOS Sonoma / iOS 17+에서 도입)
- 섹션 생성 / 이름 변경 / 삭제 / 순서 변경
- 리마인더를 섹션 간 드래그앤드롭으로 이동

### 3.3 스마트 리스트 (Smart Lists)

Apple Reminders의 6가지 기본 스마트 리스트를 구현한다.

| 스마트 리스트 | 아이콘 | 색상 | 필터 조건 |
|-------------|--------|------|----------|
| Today | 캘린더 아이콘 (오늘 날짜 표시) | `#007AFF` 파랑 | 마감일 = 오늘 + 기한 초과 |
| Scheduled | 캘린더 아이콘 | `#FF3B30` 빨강 | 마감일이 설정된 모든 항목 (날짜별 그룹) |
| All | 트레이 아이콘 | `#1C1C1E` 검정 | 전체 미완료 리마인더 (리스트별 그룹) |
| Flagged | 깃발 아이콘 | `#FF9500` 주황 | flag = true |
| Completed | 체크마크 아이콘 | `#8E8E93` 회색 | completed = true |
| Assigned to Me | 사람 아이콘 | `#5856D6` 남색 | (V1에서는 미구현) |

- 각 스마트 리스트는 건수 배지(count badge)를 표시
- 스마트 리스트 표시/숨김 토글 가능 (Apple: View > Show Smart List)

### 3.4 태그 (Tags)

- `#` 접두사로 태그 생성 (예: `#업무`, `#개인`)
- 리마인더에 복수 태그 할당
- 사이드바 하단에 태그 브라우저 표시
- 태그 클릭 시 해당 태그의 리마인더 필터링

### 3.5 검색

- 리마인더 제목 / 메모 / 태그 기반 텍스트 검색
- 검색 결과를 리스트별로 그룹화하여 표시

### 3.6 뷰 모드

- **리스트 뷰 (List View)**: 기본 뷰, 리마인더를 세로 목록으로 표시
- **컬럼 뷰 (Column View)**: 섹션별 칸반 보드 스타일 (Apple macOS Sonoma+)

---

## 4. 데이터 모델

### ReminderList
| 필드 | 타입 | 설명 |
|------|------|------|
| id | Long (PK) | 자동 생성 |
| name | String | 리스트 이름 |
| color | String | 프리셋 색상 코드 |
| icon | String | 아이콘 식별자 |
| pinned | Boolean | 상단 고정 여부 |
| displayOrder | Integer | 표시 순서 |
| createdAt | LocalDateTime | 생성일시 |
| updatedAt | LocalDateTime | 수정일시 |

### Section
| 필드 | 타입 | 설명 |
|------|------|------|
| id | Long (PK) | 자동 생성 |
| name | String | 섹션 이름 |
| displayOrder | Integer | 섹션 순서 |
| list | ReminderList (FK) | 소속 리스트 |

### Reminder
| 필드 | 타입 | 설명 |
|------|------|------|
| id | Long (PK) | 자동 생성 |
| title | String | 제목 (필수) |
| notes | String (TEXT) | 메모 |
| url | String | URL |
| dueDate | LocalDate | 마감일 |
| dueTime | LocalTime | 마감 시간 |
| priority | Enum | NONE, LOW, MEDIUM, HIGH |
| flagged | Boolean | 플래그 여부 |
| completed | Boolean | 완료 여부 |
| completedAt | LocalDateTime | 완료 일시 |
| displayOrder | Integer | 리스트 내 순서 |
| list | ReminderList (FK) | 소속 리스트 |
| section | Section (FK, nullable) | 소속 섹션 |
| parent | Reminder (FK, nullable) | 상위 리마인더 (subtask) |
| createdAt | LocalDateTime | 생성일시 |
| updatedAt | LocalDateTime | 수정일시 |

### Tag
| 필드 | 타입 | 설명 |
|------|------|------|
| id | Long (PK) | 자동 생성 |
| name | String (unique) | 태그명 (#제외) |

### ReminderTag (다대다 연결)
| 필드 | 타입 | 설명 |
|------|------|------|
| reminderId | Long (FK) | 리마인더 ID |
| tagId | Long (FK) | 태그 ID |

---

## 5. API 설계

### 리스트 API
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | /api/lists | 전체 리스트 조회 (각 건수 포함) |
| POST | /api/lists | 리스트 생성 |
| PUT | /api/lists/{id} | 리스트 수정 |
| DELETE | /api/lists/{id} | 리스트 삭제 |
| PATCH | /api/lists/{id}/pin | 핀 토글 |
| PATCH | /api/lists/reorder | 리스트 순서 변경 |

### 섹션 API
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | /api/lists/{listId}/sections | 리스트의 섹션 조회 |
| POST | /api/lists/{listId}/sections | 섹션 생성 |
| PUT | /api/sections/{id} | 섹션 수정 |
| DELETE | /api/sections/{id} | 섹션 삭제 |
| PATCH | /api/sections/reorder | 섹션 순서 변경 |

### 리마인더 API
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | /api/lists/{listId}/reminders | 리스트별 리마인더 조회 |
| POST | /api/lists/{listId}/reminders | 리마인더 생성 |
| PUT | /api/reminders/{id} | 리마인더 수정 |
| DELETE | /api/reminders/{id} | 리마인더 삭제 |
| PATCH | /api/reminders/{id}/complete | 완료 토글 |
| PATCH | /api/reminders/{id}/flag | 플래그 토글 |

### 스마트 리스트 API
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | /api/reminders/today | 오늘 + 기한 초과 리마인더 |
| GET | /api/reminders/scheduled | 예정된 리마인더 (날짜별 그룹) |
| GET | /api/reminders/all | 전체 미완료 리마인더 (리스트별 그룹) |
| GET | /api/reminders/flagged | 플래그 리마인더 |
| GET | /api/reminders/completed | 완료된 리마인더 |

### 태그 API
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | /api/tags | 전체 태그 목록 (각 건수 포함) |
| GET | /api/tags/{id}/reminders | 태그별 리마인더 조회 |

### 검색 API
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | /api/reminders/search?q={keyword} | 리마인더 검색 |

---

## 6. UI/UX 설계 (Apple Reminders 충실 재현)

### 6.1 전체 레이아웃 (3단 구조)

Apple Reminders macOS와 동일한 레이아웃:

```
┌──────────────────────────────────────────────────────────────┐
│ Toolbar: [검색바]                        [+ Add Reminder]    │
├──────────────┬───────────────────────┬───────────────────────┤
│   Sidebar    │   Reminder List       │   Detail Panel        │
│   (250px)    │   (flexible)          │   (300px, 조건부)      │
│              │                       │                       │
│ ┌──────────┐ │  리스트 제목 (컬러)      │  제목                  │
│ │Today   3 │ │  ─────────────────    │  메모                  │
│ │Sched   8 │ │  ○ 리마인더 항목 1      │  URL                  │
│ │All    12 │ │  ○ 리마인더 항목 2      │  ─────────            │
│ │Flag    2 │ │    ○ 하위작업 2-1      │  날짜                  │
│ │Done    5 │ │    ○ 하위작업 2-2      │  시간                  │
│ ├──────────┤ │  ○ 리마인더 항목 3      │  태그                  │
│ │My Lists  │ │                       │  플래그                 │
│ │🔵 개인  5 │ │  ── Section B ──      │  우선순위               │
│ │🟢 업무  8 │ │  ○ 리마인더 항목 4      │  리스트                 │
│ │🟠 쇼핑  3 │ │                       │  ─────────            │
│ ├──────────┤ │  + Add Reminder       │  하위작업 목록           │
│ │Tags      │ │                       │  + Add Subtask        │
│ │ #업무    │ │                       │                       │
│ │ #개인    │ │                       │                       │
│ ├──────────┤ │                       │                       │
│ │+ Add List│ │                       │                       │
│ └──────────┘ │                       │                       │
└──────────────┴───────────────────────┴───────────────────────┘
```

### 6.2 사이드바 (Sidebar)

**Apple Reminders와 동일한 구조**:

1. **스마트 리스트 영역** (상단)
   - 2열 그리드 카드 형태 (Apple 홈 화면 동일)
   - 각 카드: 아이콘 + 이름 + 건수 배지
   - Today 카드의 아이콘은 오늘 날짜 숫자 표시

2. **구분선**

3. **My Lists 영역**
   - 핀된 리스트 먼저 표시 (최대 9개)
   - 각 항목: 컬러 원형 아이콘 + 리스트명 + 미완료 건수
   - 드래그앤드롭으로 순서 변경
   - 우클릭 컨텍스트 메뉴: 편집, 삭제, 핀/언핀

4. **Tags 영역**
   - 사용 중인 태그 목록

5. **+ Add List 버튼** (하단)

### 6.3 리마인더 목록 (메인 영역)

- **리스트 헤더**: 리스트 컬러로 표시된 큰 제목 + 건수
- **뷰 전환**: 리스트 뷰 / 컬럼 뷰 토글
- **섹션 구분**: 섹션명 헤더로 리마인더 그룹화
- **리마인더 행**:
  - 원형 체크박스 (리스트 컬러 적용, 완료 시 채워짐 + 체크마크)
  - 제목 텍스트 (완료 시 취소선 + 회색)
  - 보조 정보: 마감일, 메모 미리보기, 하위작업 수 (회색 소텍스트)
  - 우선순위: `!` / `!!` / `!!!` (주황색)
  - 플래그: ⚑ 아이콘 (주황색)
- **하위작업**: 부모 아래 들여쓰기 표시, 펼침/접기 가능
- **완료된 항목**: "n Completed" 토글로 표시/숨김 (Apple 동일)
- **하단**: "+ Add Reminder" 인라인 입력

### 6.4 상세 패널 (Detail Panel)

리마인더 클릭 시 우측에 슬라이드로 열리는 패널.
**Apple Reminders 편집 화면과 동일한 필드 순서**:

1. 제목 (큰 텍스트 입력)
2. 메모 (여러 줄 텍스트)
3. URL
4. 구분선
5. 날짜 토글 + 날짜 피커
6. 시간 토글 + 시간 피커
7. 태그 선택/입력
8. 플래그 토글
9. 우선순위 선택 (None / Low / Medium / High)
10. 리스트 드롭다운 (컬러 아이콘 포함)
11. 구분선
12. 하위 작업 목록
13. "+ Add Subtask" 버튼

### 6.5 컬럼 뷰 (Column View)

- 리스트의 섹션을 칸반 보드 형태의 컬럼으로 표시
- 각 컬럼 = 하나의 섹션
- 섹션 없는 항목은 "Others" 컬럼에 표시
- 리마인더를 컬럼 간 드래그앤드롭으로 이동

### 6.6 리스트 생성/편집 모달

Apple Reminders와 동일:
- 상단: 선택된 색상 + 아이콘의 큰 원형 미리보기
- 리스트 이름 입력
- 12가지 색상 원형 팔레트 (선택 시 체크마크)
- 아이콘 선택 그리드

### 6.7 디자인 시스템

**폰트**:
- 시스템 폰트 스택: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`

**색상 토큰**:
| 토큰 | 라이트 | 다크 |
|------|--------|------|
| bg-primary | `#FFFFFF` | `#1C1C1E` |
| bg-sidebar | `#F2F2F7` | `#2C2C2E` |
| bg-detail | `#FFFFFF` | `#2C2C2E` |
| border | `#E5E5EA` | `#38383A` |
| text-primary | `#1C1C1E` | `#FFFFFF` |
| text-secondary | `#8E8E93` | `#8E8E93` |
| accent | `#007AFF` | `#0A84FF` |

**리스트 프리셋 12색** (Apple 동일):
| 색상 | HEX | 색상 | HEX |
|------|-----|------|-----|
| Red | `#FF3B30` | Indigo | `#5856D6` |
| Orange | `#FF9500` | Purple | `#AF52DE` |
| Yellow | `#FFCC00` | Pink | `#FF2D55` |
| Green | `#34C759` | Brown | `#A2845E` |
| Teal | `#5AC8FA` | Gray | `#8E8E93` |
| Blue | `#007AFF` | Black | `#1C1C1E` |

**인터랙션**:
- 체크 애니메이션: 원 채워짐 (0.3s ease)
- 상세 패널: 우측 슬라이드인 (0.25s ease)
- 리스트 전환: 페이드 트랜지션
- 드래그앤드롭: 리스트 순서, 섹션 순서, 리마인더 이동

**반응형**:
| 브레이크포인트 | 레이아웃 |
|-------------|---------|
| ≥1024px (데스크탑) | 사이드바 + 메인 + 상세 패널 3단 |
| 768~1023px (태블릿) | 사이드바 + 메인 2단, 상세는 모달 |
| <768px (모바일) | 단일 화면 전환 (네비게이션 스택) |

**다크 모드**: `prefers-color-scheme` 자동 감지 + 수동 토글

---

## 7. 개발 순서

### Phase 1: Backend API
1. 엔티티 (ReminderList, Section, Reminder, Tag) + Repository
2. Service 레이어
3. REST Controller (리스트, 섹션, 리마인더, 태그, 스마트 리스트, 검색)
4. 테스트

### Phase 2: Frontend 기본
1. Next.js 프로젝트 셋업
2. 사이드바 (스마트 리스트 카드 + My Lists)
3. 리마인더 목록 + CRUD + 인라인 추가
4. 상세 패널 (모든 필드)
5. 완료/플래그 토글 + 체크 애니메이션

### Phase 3: 고급 기능
1. 섹션 (생성, 편집, 삭제)
2. 컬럼 뷰 (칸반)
3. 하위 작업 (Subtask)
4. 태그 시스템
5. 검색
6. 드래그앤드롭 (리스트 순서, 섹션, 리마인더 이동)
7. 다크 모드
8. 반응형 레이아웃

---

## 8. 범위 외 (Out of Scope)
- 사용자 인증/로그인 (단일 사용자)
- 위치 기반 알림 (Arriving/Leaving)
- When Messaging (연락처 기반 알림)
- 이미지/스캔 첨부
- 반복 리마인더 (Repeat/End Repeat)
- Early Reminder (사전 알림)
- Urgent 마킹
- Assigned to Me 스마트 리스트
- 리스트 공유/협업
- 푸시 알림
- 리스트 템플릿
- Apple Intelligence 제안
- iCloud 동기화
