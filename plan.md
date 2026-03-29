# Development Plan: Reminder Web Application

> spec.md 기준으로 단순한 것부터 점진적으로 기능을 추가하는 방식으로 개발한다.

---

## 기술 스택 상세

### Backend
| 기술 | 버전 | 용도 |
|------|------|------|
| Spring Boot | 4.0.5 | 애플리케이션 프레임워크 |
| Spring Framework | 7.0 | 코어 프레임워크 |
| Java | 21 (LTS) | 언어 |
| Spring Data JPA | (Boot 관리) | ORM / Repository 추상화 |
| Hibernate | 7.1 | JPA 구현체 (Jakarta Persistence 3.2) |
| H2 Database | 2.4 | 인메모리 DB (개발/데모용) |
| Lombok | (Boot 관리) | 보일러플레이트 코드 제거 |
| Gradle | 9.x (Kotlin DSL) | 빌드 도구 |

**Backend 구조**:
```
src/main/java/ysk/ai/reminder/
├── ReminderApplication.java
├── domain/                    # 엔티티, Enum
│   ├── ReminderList.java
│   ├── Section.java
│   ├── Reminder.java
│   ├── Tag.java
│   └── Priority.java         # Enum: NONE, LOW, MEDIUM, HIGH
├── repository/                # Spring Data JPA Repository
├── service/                   # 비즈니스 로직
├── controller/                # REST Controller
├── dto/                       # Request/Response DTO
└── config/                    # CORS, WebMvc 설정
```

### Frontend
| 기술 | 버전 | 용도 |
|------|------|------|
| Next.js | latest (App Router) | React 프레임워크 |
| React | 19+ | UI 라이브러리 |
| TypeScript | 5.x | 타입 안전성 |
| Tailwind CSS | 4.x | 유틸리티 기반 스타일링 |
| @dnd-kit | latest | 드래그앤드롭 (Phase 5) |

**Frontend 구조**:
```
frontend/
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── layout.tsx         # 루트 레이아웃 (3단 구조)
│   │   └── page.tsx           # 메인 페이지
│   ├── components/
│   │   ├── sidebar/           # 사이드바 컴포넌트
│   │   ├── reminder-list/     # 리마인더 목록 컴포넌트
│   │   └── detail-panel/      # 상세 패널 컴포넌트
│   ├── hooks/                 # 커스텀 훅
│   ├── lib/                   # API 클라이언트, 유틸
│   └── types/                 # TypeScript 타입 정의
├── tailwind.config.ts
└── package.json
```

### API 통신
- REST API (JSON)
- Backend 포트: `8080`
- Frontend 포트: `3000`
- CORS 설정: Backend에서 `localhost:3000` 허용

---

## Phase 1: Backend 기초 + 리스트/리마인더 CRUD

> 가장 기본적인 엔티티와 CRUD API를 구축한다.

### 1-1. 엔티티 (최소 구성)

**ReminderList**
- id, name, color, displayOrder, createdAt, updatedAt

**Reminder**
- id, title, notes, dueDate, dueTime, priority(Enum), flagged, completed, completedAt, displayOrder, list(FK), createdAt, updatedAt

### 1-2. Repository
- `ReminderListRepository extends JpaRepository<ReminderList, Long>`
- `ReminderRepository extends JpaRepository<Reminder, Long>`
  - `findByListIdAndCompletedFalseOrderByDisplayOrder(Long listId)`
  - `findByListIdAndCompletedTrueOrderByCompletedAtDesc(Long listId)`

### 1-3. Service
- `ReminderListService`: CRUD + 건수 조회
- `ReminderService`: CRUD + 완료 토글 + 플래그 토글

### 1-4. REST Controller + DTO
- `ReminderListController`: GET/POST/PUT/DELETE /api/lists
- `ReminderController`: GET/POST/PUT/DELETE /api/lists/{listId}/reminders, PATCH complete/flag

### 1-5. 설정
- CORS 설정 (WebMvcConfigurer)
- application.yml: H2 콘솔, JPA ddl-auto

### 1-6. 테스트
- 각 Controller에 대한 통합 테스트 (@SpringBootTest + MockMvc)

### 완료 기준
- [ ] H2 콘솔에서 테이블 확인 가능
- [ ] Postman/curl로 리스트 CRUD 동작
- [ ] Postman/curl로 리마인더 CRUD 동작
- [ ] 완료/플래그 토글 동작
- [ ] 테스트 통과

---

## Phase 2: Frontend 기본 레이아웃 + 리스트/리마인더 CRUD

> Apple Reminders의 3단 레이아웃을 구성하고 기본 CRUD를 연결한다.

### 2-1. Next.js 프로젝트 셋업
- `npx create-next-app@latest frontend --typescript --tailwind --app`
- API 클라이언트 설정 (fetch wrapper)
- TypeScript 타입 정의 (ReminderList, Reminder, Priority)

### 2-2. 레이아웃 (3단 구조)
- `layout.tsx`: 사이드바(250px) + 메인(flexible) + 상세패널(300px, 조건부)
- 디자인 토큰: spec.md 6.7 색상 토큰을 Tailwind CSS 변수로 설정
- 시스템 폰트 스택 적용

### 2-3. 사이드바 (기본)
- My Lists 영역만 먼저 구현 (스마트 리스트는 Phase 3)
- 리스트 목록: 컬러 원형 아이콘 + 이름 + 건수 배지
- 리스트 선택 시 메인 영역에 해당 리마인더 표시
- "+ Add List" 버튼

### 2-4. 리스트 생성/편집 모달
- 리스트 이름 입력
- 12가지 프리셋 색상 팔레트 (원형, 선택 시 체크마크)
- 생성/수정/삭제

### 2-5. 리마인더 목록 (메인 영역)
- 리스트 헤더: 리스트 컬러 큰 제목 + 건수
- 리마인더 행: 원형 체크박스(리스트 컬러) + 제목 + 보조정보(마감일, 메모 미리보기)
- 우선순위 표시: `!` / `!!` / `!!!`
- 플래그 표시: ⚑ 아이콘
- 완료 시 취소선 + 회색 처리
- "n Completed" 접기/펼치기 토글
- "+ Add Reminder" 인라인 입력

### 2-6. 완료/플래그 토글
- 체크박스 클릭 시 완료 토글 (원 채워지는 애니메이션 0.3s)
- 플래그 아이콘 클릭 시 플래그 토글

### 2-7. 상세 패널
- 리마인더 클릭 시 우측 슬라이드인 (0.25s)
- 필드: 제목, 메모, URL, 날짜 피커, 시간 피커, 플래그 토글, 우선순위, 리스트 드롭다운
- 변경 시 자동 저장 (debounce)

### 완료 기준
- [ ] 3단 레이아웃 렌더링
- [ ] 리스트 CRUD (생성 모달, 색상 선택)
- [ ] 리마인더 목록 표시 + 인라인 추가
- [ ] 완료 체크 애니메이션 동작
- [ ] 상세 패널 슬라이드인 + 필드 편집

---

## Phase 3: 스마트 리스트

> Apple Reminders의 핵심 UX인 스마트 리스트를 추가한다.

### 3-1. Backend - 스마트 리스트 API
- `GET /api/reminders/today`: 마감일 = 오늘 OR 기한 초과 (overdue)
- `GET /api/reminders/scheduled`: 마감일 존재, 날짜별 그룹 (Map<LocalDate, List<Reminder>>)
- `GET /api/reminders/all`: 전체 미완료, 리스트별 그룹
- `GET /api/reminders/flagged`: flagged = true
- `GET /api/reminders/completed`: completed = true, 최신 완료순
- 각 스마트 리스트 건수 조회: `GET /api/reminders/counts`

### 3-2. Frontend - 사이드바 스마트 리스트 카드
- 사이드바 상단에 2열 그리드 카드 배치
- Today (파랑), Scheduled (빨강), All (검정), Flagged (주황), Completed (회색)
- 각 카드에 건수 배지 표시
- Today 카드 아이콘에 오늘 날짜 숫자 표시

### 3-3. Frontend - 스마트 리스트 뷰
- **Today**: 오늘 마감 + 기한 초과 리마인더 목록
- **Scheduled**: 날짜별 그룹 헤더 (오늘, 내일, 이번 주, 날짜별...)
- **All**: 리스트별 그룹 헤더 (각 리스트명 + 컬러)
- **Flagged**: 플래그된 리마인더 목록
- **Completed**: 완료된 리마인더 목록 (완료일시 표시)

### 완료 기준
- [ ] 사이드바에 스마트 리스트 카드 그리드 표시
- [ ] 각 카드 건수 배지 실시간 반영
- [ ] Today/Scheduled/All/Flagged/Completed 각각 정확한 필터링
- [ ] Scheduled 날짜별 그룹, All 리스트별 그룹

---

## Phase 4: 하위 작업 (Subtasks) + URL 필드

> 리마인더에 깊이를 추가한다.

### 4-1. Backend
- Reminder 엔티티에 `parent` 자기참조 FK 추가 (이미 모델에 존재)
- `GET /api/reminders/{id}/subtasks`: 하위 작업 조회
- 리마인더 생성 시 `parentId` 파라미터 지원
- 부모 리마인더 조회 시 subtasks eager/lazy 로딩 결정

### 4-2. Frontend
- 리마인더 목록에서 하위작업 들여쓰기 표시
- 펼침/접기 토글 (chevron 아이콘)
- 상세 패널 하단에 하위작업 목록 + "+ Add Subtask" 버튼
- 하위작업도 동일한 체크박스/완료 토글 지원

### 4-3. URL 필드
- 상세 패널에 URL 입력 필드
- 유효한 URL 입력 시 링크 아이콘 + 클릭 가능

### 완료 기준
- [ ] 리마인더에 ���위작업 추가/삭제
- [ ] 목록에서 하위작업 들여쓰기 표시
- [ ] 펼침/접기 동작
- [ ] URL 필드 저장 및 링크 표시

---

## Phase 5: 섹션 (Sections) + 드래그앤드롭

> 리스트 내부를 섹션으로 구분하고, 순서 변경을 지원한다.

### 5-1. Backend - Section 엔티티 + API
- Section 엔티티: id, name, displayOrder, list(FK)
- Reminder에 section(FK, nullable) 추가
- Section CRUD API: GET/POST/PUT/DELETE, reorder

### 5-2. Frontend - 섹션 표시
- 리마인더 목록에 섹션 헤더 구분 표시
- 섹션 추가/이름 변경/삭제 UI
- 섹션 없는 리마인더는 최상단에 표시

### 5-3. 드래그앤드롭 (@dnd-kit)
- 사이드바: 리스트 순서 변경
- 메인 영역: 리마인더 순서 변경
- 메인 영역: 리마인더를 다른 섹션으로 이동
- 순서 변경 시 PATCH /reorder API 호출

### 5-4. 리스트 핀 (Pin)
- 사이드바에서 리스트 우클릭 → "Pin" 메뉴
- 핀된 리스트는 My Lists 최상단에 표시 (최대 9개)
- PATCH /api/lists/{id}/pin API

### 완료 기준
- [ ] 섹션 CRUD 동작
- [ ] 리마인더가 섹션별로 그룹화 표시
- [ ] 드래그앤드롭으로 리스트/리마인더/섹션 순서 변경
- [ ] 리스트 핀/언핀 동작

---

## Phase 6: 태그 (Tags) + 검색

> 리마인더에 태그를 부여하고, 전체 검색을 지원한다.

### 6-1. Backend - Tag 엔티티 + API
- Tag 엔티티: id, name(unique)
- ReminderTag 다대다 매핑 테이블 (JPA @ManyToMany)
- `GET /api/tags`: 전체 태그 (각 건수)
- `GET /api/tags/{id}/reminders`: 태그별 리마인더
- 리마인더 생성/수정 시 태그 연결

### 6-2. Backend - 검색 API
- `GET /api/reminders/search?q={keyword}`
- 제목 + 메모 + 태그명 LIKE 검색
- 결과를 리스트별로 그룹화

### 6-3. Frontend - 태그 UI
- 상세 패널: 태그 입력 (# 접두사, 자동완성)
- 사이드바 하단: Tags 영역 (사용 중인 태그 목록)
- 태그 클릭 시 해당 태그 리마인더 필터링

### 6-4. Frontend - 검색
- 툴바 검색바 (돋보기 아이콘)
- 실시간 검색 (debounce 300ms)
- 검색 결과를 리스트별 그룹으로 표시

### 완료 기준
- [ ] 리마인더에 태그 추가/제거
- [ ] 사이드바 태그 브라우저 동작
- [ ] 검색바 입력 → 결과 표시

---

## Phase 7: 컬럼 뷰 + 리스트 아이콘

> 칸반 보드 스타일 뷰와 리스트 아이콘 커스터마이징을 추가한다.

### 7-1. 컬럼 뷰 (Column View)
- 리스트 뷰 ↔ 컬럼 뷰 토글 버튼
- 컬럼 뷰: 각 섹션이 하나의 컬럼 (가로 스크롤)
- 섹션 없는 항목은 "Others" 컬럼
- 컬럼 간 드래그앤드롭으로 리마인더 이동

### 7-2. 리스트 아이콘
- ReminderList 엔티티에 icon 필드 활용
- 리스트 생성/편집 모달에 아이콘 선택 그리드 추가
- 사이드바에서 컬러 원 안에 아이콘 표시

### 완료 기준
- [ ] 리스트 뷰 ↔ 컬럼 뷰 전환
- [ ] 컬럼 뷰에서 섹션별 컬럼 표시
- [ ] ���스트 아이콘 선택 및 표시

---

## Phase 8: 다크 모드 + 반응형 + 폴리싱

> 최종 완성도를 높인다.

### 8-1. 다크 모드
- `prefers-color-scheme` 미디어 쿼리 자동 감지
- 수동 토글 버튼 (라이트/다크/시스템)
- spec.md 6.7 색상 토큰의 다크 모드 값 적용
- Tailwind CSS `dark:` 변형 활용

### 8-2. 반응형 레이아웃
- **데스크탑 (≥1024px)**: 사이드바 + 메인 + 상세 패널 3단
- **태블릿 (768~1023px)**: 사이드바 + 메인 2단, 상세는 모달
- **모바일 (<768px)**: 단일 화면 네비게이션 스택 (사이드바 → 리스트 → 상세)
- 사이드바 토글 (햄버거 메뉴)

### 8-3. 애니메이션 폴리싱
- 완료 체크: 원 채워지는 애니메이션 (0.3s ease)
- 상세 패널: 슬라이드인/아웃 (0.25s ease)
- 리스트 전환: 페이드 트랜지션
- 삭제: fade-out 애니메이션
- 스마트 리스트 건수 변경 시 숫자 트랜지션

### 8-4. UX 디테일
- 빈 상태 (Empty State): 리스트에 리마인더가 없을 때 안내 메시지
- 삭제 확인 다이얼로그
- 키보드 단축키: Enter(추가), Escape(취소), Tab(들여쓰기→하위작업)
- 리스트 삭제 시 소속 리마인더 처리 (확인 후 일괄 삭제)

### 완료 기준
- [ ] 다크 모드 전환 동작
- [ ] 모바일/태블릿/데스크탑 레이아웃 정상
- [ ] 모든 애니메이션 자연스럽게 동작
- [ ] 빈 상태, 삭제 확인 등 엣지 케이스 처리
