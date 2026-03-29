# Task List: Reminder Web Application

> 각 Phase별 세부 작업 체크리스트. 완료 시 `[x]`로 표시한다.

---

## Phase 1: Backend 기초 + 리스트/리마인더 CRUD

### 1-1. 프로젝트 설정
- [ ] CORS 설정 클래스 작성 (`WebConfig.java` - localhost:3000 허용)
- [ ] application.yml H2 콘솔 활성화 확인
- [ ] application.yml JPA ddl-auto: create-drop 설정 확인

### 1-2. 도메인 엔티티
- [ ] `Priority` Enum 생성 (NONE, LOW, MEDIUM, HIGH)
- [ ] `ReminderList` 엔티티 생성 (id, name, color, displayOrder, createdAt, updatedAt)
- [ ] `Reminder` 엔티티 생성 (id, title, notes, dueDate, dueTime, priority, flagged, completed, completedAt, displayOrder, list FK, createdAt, updatedAt)
- [ ] `@PrePersist` / `@PreUpdate`로 createdAt, updatedAt 자동 설정

### 1-3. Repository
- [ ] `ReminderListRepository` 생성 (JpaRepository)
- [ ] `ReminderRepository` 생성 (JpaRepository)
- [ ] 미완료 리마인더 조회 쿼리 메서드 (`findByListIdAndCompletedFalseOrderByDisplayOrder`)
- [ ] 완료된 리마인더 조회 쿼리 메서드 (`findByListIdAndCompletedTrueOrderByCompletedAtDesc`)

### 1-4. DTO
- [ ] `ReminderListRequest` DTO (name, color)
- [ ] `ReminderListResponse` DTO (id, name, color, displayOrder, reminderCount, createdAt)
- [ ] `ReminderRequest` DTO (title, notes, dueDate, dueTime, priority, flagged)
- [ ] `ReminderResponse` DTO (전체 필드)

### 1-5. Service
- [ ] `ReminderListService` - 전체 리스트 조회 (건수 포함)
- [ ] `ReminderListService` - 리스트 생성
- [ ] `ReminderListService` - 리스트 수정
- [ ] `ReminderListService` - 리스트 삭제 (소속 리마인더 일괄 삭제)
- [ ] `ReminderService` - 리스트별 미완료 리마인더 조회
- [ ] `ReminderService` - 리스트별 완료 리마인더 조회
- [ ] `ReminderService` - 리마인더 생성 (displayOrder 자동 부여)
- [ ] `ReminderService` - 리마인더 수정
- [ ] `ReminderService` - 리마인더 삭제
- [ ] `ReminderService` - 완료 토글 (completed 반전 + completedAt 설정/해제)
- [ ] `ReminderService` - 플래그 토글

### 1-6. Controller
- [ ] `ReminderListController` - GET /api/lists (전체 리스트 조회)
- [ ] `ReminderListController` - POST /api/lists (리스트 생성)
- [ ] `ReminderListController` - PUT /api/lists/{id} (리스트 수정)
- [ ] `ReminderListController` - DELETE /api/lists/{id} (리스트 삭제)
- [ ] `ReminderController` - GET /api/lists/{listId}/reminders (리마인더 조회)
- [ ] `ReminderController` - POST /api/lists/{listId}/reminders (리마인더 생성)
- [ ] `ReminderController` - PUT /api/reminders/{id} (리마인더 수정)
- [ ] `ReminderController` - DELETE /api/reminders/{id} (리마인더 삭제)
- [ ] `ReminderController` - PATCH /api/reminders/{id}/complete (완료 토글)
- [ ] `ReminderController` - PATCH /api/reminders/{id}/flag (플래그 토글)

### 1-7. 테스트
- [ ] `ReminderListControllerTest` - 리스트 CRUD 통합 테스트
- [ ] `ReminderControllerTest` - 리마인더 CRUD 통합 테스트
- [ ] `ReminderControllerTest` - 완료/플래그 토글 테스트
- [ ] `./gradlew build` 성공 확인

---

## Phase 2: Frontend 기본 레이아웃 + 리스트/리마인더 CRUD

### 2-1. Next.js 프로젝트 셋업
- [ ] `npx create-next-app@latest frontend` (TypeScript, Tailwind, App Router)
- [ ] API 클라이언트 유틸 작성 (`lib/api.ts` - fetch wrapper, baseURL: localhost:8080)
- [ ] TypeScript 타입 정의 (`types/index.ts` - ReminderList, Reminder, Priority)
- [ ] Tailwind CSS 디자인 토큰 설정 (spec.md 6.7 색상 토큰 → CSS 변수)
- [ ] 시스템 폰트 스택 적용 (`-apple-system, BlinkMacSystemFont, ...`)

### 2-2. 3단 레이아웃
- [ ] `layout.tsx` - 루트 레이아웃 (사이드바 250px + 메인 flexible + 상세 300px)
- [ ] 사이드바 / 메인 / 상세패널 영역 분리
- [ ] 상세 패널은 리마인더 선택 시에만 표시 (조건부 렌더링)

### 2-3. 사이드바 (My Lists)
- [ ] 리스트 목록 컴포넌트 (컬러 원형 아이콘 + 이름 + 건수 배지)
- [ ] 리스트 선택 상태 관리 (선택된 리스트 하이라이트)
- [ ] 리스트 클릭 시 메인 영역에 해당 리마인더 표시
- [ ] "+ Add List" 버튼

### 2-4. 리스트 생성/편집 모달
- [ ] 모달 컴포넌트 (오버레이 + 중앙 배치)
- [ ] 리스트 이름 입력 필드
- [ ] 12가지 프리셋 색상 원형 팔레트 (선택 시 체크마크)
- [ ] 상단 미리보기 (선택 색상의 큰 원형 아이콘)
- [ ] 생성 API 연결 (POST /api/lists)
- [ ] 수정 API 연결 (PUT /api/lists/{id})
- [ ] 삭제 기능 (DELETE /api/lists/{id} + 확인 다이얼로그)

### 2-5. 리마인더 목록 (메인 영역)
- [ ] 리스트 헤더 (리스트 컬러 큰 제목 + 미완료 건수)
- [ ] 리마인더 행 컴포넌트 (원형 체크박스 + 제목 + 보조정보)
- [ ] 체크박스에 리스트 컬러 적용
- [ ] 마감일 표시 (보조 텍스트, 회색)
- [ ] 메모 미리보기 (1줄, 회색)
- [ ] 우선순위 표시 (`!` / `!!` / `!!!`, 주황색)
- [ ] 플래그 아이콘 표시 (⚑, 주황색)
- [ ] 완료된 항목: 취소선 + 회색 처리
- [ ] "n Completed" 접기/펼치기 토글
- [ ] "+ Add Reminder" 인라인 입력 (하단, 클릭 시 텍스트 필드 활성화)
- [ ] 리마인더 생성 API 연결 (POST)

### 2-6. 완료/플래그 토글
- [ ] 체크박스 클릭 → PATCH /api/reminders/{id}/complete 호출
- [ ] 완료 체크 애니메이션 (원 채워지는 효과, 0.3s ease)
- [ ] 플래그 아이콘 클릭 → PATCH /api/reminders/{id}/flag 호출

### 2-7. 상세 패널 (Detail Panel)
- [ ] 우측 슬라이드인 패널 (0.25s ease 애니메이션)
- [ ] 제목 입력 (큰 텍스트)
- [ ] 메모 입력 (여러 줄 텍스트)
- [ ] URL 입력
- [ ] 날짜 피커 (토글 + date input)
- [ ] 시간 피커 (토글 + time input)
- [ ] 플래그 토글 스위치
- [ ] 우선순위 선택 (None / Low / Medium / High)
- [ ] 리스트 드롭다운 (컬러 아이콘 포함)
- [ ] 변경 시 자동 저장 (debounce 500ms → PUT /api/reminders/{id})
- [ ] 패널 닫기 버튼 / 바깥 클릭 시 닫기

---

## Phase 3: 스마트 리스트

### 3-1. Backend API
- [ ] `SmartListService` - Today 조회 (dueDate = today OR dueDate < today, completed = false)
- [ ] `SmartListService` - Scheduled 조회 (dueDate IS NOT NULL, completed = false, 날짜별 그룹)
- [ ] `SmartListService` - All 조회 (completed = false, 리스트별 그룹)
- [ ] `SmartListService` - Flagged 조회 (flagged = true, completed = false)
- [ ] `SmartListService` - Completed 조회 (completed = true, completedAt DESC)
- [ ] `SmartListService` - Counts 조회 (각 스마트 리스트 건수 일괄 반환)
- [ ] `SmartListController` - GET /api/reminders/today
- [ ] `SmartListController` - GET /api/reminders/scheduled
- [ ] `SmartListController` - GET /api/reminders/all
- [ ] `SmartListController` - GET /api/reminders/flagged
- [ ] `SmartListController` - GET /api/reminders/completed
- [ ] `SmartListController` - GET /api/reminders/counts
- [ ] 스마트 리스트 통합 테스트

### 3-2. Frontend - 사이드바 스마트 리스트 카드
- [ ] 스마트 리스트 카드 컴포넌트 (아이콘 + 이름 + 건수 배지)
- [ ] 사이드바 상단 2열 그리드 배치 (Today, Scheduled, All, Flagged, Completed)
- [ ] Today 카드: 파랑 아이콘에 오늘 날짜 숫자 표시
- [ ] Scheduled 카드: 빨강 캘린더 아이콘
- [ ] All 카드: 검정 트레이 아이콘
- [ ] Flagged 카드: 주황 깃발 아이콘
- [ ] Completed 카드: 회색 체크마크 아이콘
- [ ] 건수 배지 API 연결 (GET /api/reminders/counts)
- [ ] 카드 클릭 시 메인 영역에 해당 스마트 리스트 뷰 표시

### 3-3. Frontend - 스마트 리스트 뷰
- [ ] Today 뷰: 오늘 마감 + 기한 초과 리마인더 목록 (overdue 섹션 구분)
- [ ] Scheduled 뷰: 날짜별 그룹 헤더 (오늘, 내일, 날짜별 구분)
- [ ] All 뷰: 리스트별 그룹 헤더 (리스트명 + 컬러)
- [ ] Flagged 뷰: 플래그 리마인더 목록
- [ ] Completed 뷰: 완료 리마인더 목록 (완료일시 표시)
- [ ] 스마트 리스트에서도 리마인더 클릭 시 상세 패널 열림
- [ ] 스마트 리스트에서 완료/플래그 토글 시 건수 배지 실시간 갱신

---

## Phase 4: 하위 작업 (Subtasks) + URL 필드

### 4-1. Backend - Subtask
- [ ] Reminder 엔티티에 `parent` 자기참조 관계 추가 (@ManyToOne, nullable)
- [ ] Reminder 엔티티에 `children` 리스트 추가 (@OneToMany, mappedBy parent)
- [ ] `ReminderRepository` - 부모가 없는 최상위 리마인더만 조회하는 쿼리 추가
- [ ] `ReminderService` - 하위작업 포함 리마인더 조회 로직
- [ ] `ReminderRequest` DTO에 `parentId` 필드 추가
- [ ] 하위작업 생성 시 부모와 동일 리스트 강제
- [ ] 부모 삭제 시 하위작업 일괄 삭제 (cascade)

### 4-2. Frontend - Subtask UI
- [ ] 리마인더 목록에서 하위작업 들여쓰기 표시 (padding-left)
- [ ] 부모 리마인더 옆 펼침/접기 chevron 아이콘
- [ ] 펼침/접기 상태 관리 (기본: 펼침)
- [ ] 하위작업도 동일한 체크박스/완료 토글 지원
- [ ] 상세 패널 하단: 하위작업 목록 표시
- [ ] 상세 패널: "+ Add Subtask" 버튼 → 인라인 입력
- [ ] 하위작업 삭제 기능

### 4-3. URL 필드
- [ ] 상세 패널에 URL 입력 필드 추가
- [ ] URL 유효성 간단 체크
- [ ] 유효한 URL: 링크 아이콘 + 클릭 시 새 탭 열기

---

## Phase 5: 섹션 (Sections) + 드래그앤드롭

### 5-1. Backend - Section 엔티티 + API
- [ ] `Section` 엔티티 생성 (id, name, displayOrder, list FK)
- [ ] `Reminder` 엔티티에 `section` FK 추가 (nullable)
- [ ] `SectionRepository` 생성
- [ ] `SectionService` - CRUD + 순서 변경
- [ ] `SectionController` - GET /api/lists/{listId}/sections
- [ ] `SectionController` - POST /api/lists/{listId}/sections
- [ ] `SectionController` - PUT /api/sections/{id}
- [ ] `SectionController` - DELETE /api/sections/{id} (소속 리마인더 섹션 null로)
- [ ] `SectionController` - PATCH /api/sections/reorder
- [ ] `ReminderListController` - PATCH /api/lists/reorder (리스트 순서 변경)
- [ ] Section 통합 테스트

### 5-2. Frontend - 섹션 표시
- [ ] 리마인더 목록에 섹션 헤더 표시 (섹션명, 구분선)
- [ ] 섹션 없는 리마인더는 최상단에 표시
- [ ] 섹션 추가 UI ("+ Add Section" 버튼)
- [ ] 섹션 이름 인라인 편집 (더블클릭)
- [ ] 섹션 삭제 (우클릭 메뉴 또는 삭제 아이콘)

### 5-3. 드래그앤드롭 (@dnd-kit 설치 + 적용)
- [ ] `@dnd-kit/core`, `@dnd-kit/sortable` 패키지 설치
- [ ] 사이드바: 리스트 드래그앤드롭 순서 변경 → PATCH /api/lists/reorder
- [ ] 메인 영역: 리마인더 드래그앤드롭 순서 변경
- [ ] 메인 영역: 리마인더를 다른 섹션으로 드래그앤드롭 이동
- [ ] 드래그 중 시각적 피드백 (드래그 미리보기, 드롭 영역 하이라이트)

### 5-4. 리스트 핀 (Pin)
- [ ] Backend: `ReminderList` 엔티티에 `pinned` 필드 추가 (Boolean)
- [ ] Backend: PATCH /api/lists/{id}/pin 토글 API
- [ ] Backend: 핀 최대 9개 제한 로직
- [ ] Frontend: 사이드바 리스트 우클릭 컨텍스트 메뉴 (편집, 삭제, 핀/언핀)
- [ ] Frontend: 핀된 리스트를 My Lists 최상단에 표시

---

## Phase 6: 태그 (Tags) + 검색

### 6-1. Backend - Tag
- [ ] `Tag` 엔티티 생성 (id, name unique)
- [ ] `Reminder` 엔티티에 `@ManyToMany` tags 관계 추가 (join table: reminder_tag)
- [ ] `TagRepository` 생성
- [ ] `TagService` - 전체 태그 목록 (각 리마인더 건수 포함)
- [ ] `TagService` - 태그별 리마인더 조회
- [ ] `TagController` - GET /api/tags
- [ ] `TagController` - GET /api/tags/{id}/reminders
- [ ] `ReminderService` - 리마인더 생성/수정 시 태그 연결 로직 (없으면 자동 생성)

### 6-2. Backend - 검색
- [ ] `ReminderRepository` - 제목 + 메모 + 태그명 LIKE 검색 쿼리 (@Query JPQL)
- [ ] `ReminderService` - 검색 결과 리스트별 그룹화
- [ ] `ReminderController` - GET /api/reminders/search?q={keyword}
- [ ] 검색 통합 테스트

### 6-3. Frontend - 태그 UI
- [ ] 상세 패널: 태그 입력 컴포넌트 (# 접두사 자동 추가)
- [ ] 태그 자동완성 (기존 태그 목록에서 필터)
- [ ] 태그 칩 표시 (삭제 가능)
- [ ] 사이드바 하단: Tags 영역 (접기/펼치기)
- [ ] 태그 목록 표시 (각 태그명 + 건수)
- [ ] 태그 클릭 시 메인 영역에 해당 태그 리마인더 필터링

### 6-4. Frontend - 검색
- [ ] 툴바에 검색바 컴포넌트 (돋보기 아이콘 + 입력)
- [ ] 검색 입력 시 debounce 300ms 적용
- [ ] GET /api/reminders/search?q= 호출
- [ ] 검색 결과를 리스트별 그룹 헤더로 표시
- [ ] 검색 결과에서도 리마인더 클릭 시 상세 패널 열림
- [ ] 검색어 초기화 (X 버튼)

---

## Phase 7: 컬럼 뷰 + 리스트 아이콘

### 7-1. 컬럼 뷰 (Column View)
- [ ] 리스트 헤더에 뷰 전환 토글 버튼 (리스트 뷰 ↔ 컬럼 뷰)
- [ ] 컬럼 뷰 컴포넌트 (가로 스크롤 컨테이너)
- [ ] 각 섹션 = 하나의 컬럼 (세로 카드 목록)
- [ ] 섹션 없는 항목은 "Others" 컬럼에 표시
- [ ] 컬럼 간 드래그앤드롭으로 리마인더 이동 (@dnd-kit 확장)
- [ ] 컬럼 내 리마인더 순서 변경
- [ ] 뷰 상태 로컬 저장 (localStorage)

### 7-2. 리스트 아이콘
- [ ] 프리셋 아이콘 목록 정의 (목록, 책갈피, 선물, 생일, 업무, 쇼핑 등)
- [ ] Backend: `ReminderList` 엔티티 `icon` 필드 확인 (이미 존재)
- [ ] 리스트 생성/편집 모달에 아이콘 선택 그리드 추가
- [ ] 사이드바에서 컬러 원 안에 아이콘 표시
- [ ] 스마트 리스트 카드에도 각 고유 아이콘 적용

---

## Phase 8: 다크 모드 + 반응형 + 폴리싱

### 8-1. 다크 모드
- [ ] Tailwind CSS `darkMode: 'class'` 설정
- [ ] 테마 토글 버튼 컴포넌트 (라이트 / 다크 / 시스템)
- [ ] `prefers-color-scheme` 미디어 쿼리 자동 감지
- [ ] spec.md 색상 토큰 다크 모드 값 CSS 변수 적용
- [ ] 사이드바 배경색 다크 모드 적용 (#F2F2F7 → #2C2C2E)
- [ ] 메인/상세 영역 다크 모드 적용
- [ ] 텍스트, 구분선, 아이콘 다크 모드 대응
- [ ] 테마 선택 localStorage 저장

### 8-2. 반응형 레이아웃
- [ ] 데스크탑 (≥1024px): 사이드바 + 메인 + 상세 패널 3단
- [ ] 태블릿 (768~1023px): 사이드바 + 메인 2단, 상세는 모달로 표시
- [ ] 모바일 (<768px): 단일 화면 네비게이션 스택
- [ ] 모바일: 사이드바 → 리스트 → 상세 화면 전환
- [ ] 햄버거 메뉴 버튼으로 사이드바 토글 (태블릿/모바일)
- [ ] 사이드바 오버레이 (모바일에서 바깥 클릭 시 닫기)

### 8-3. 애니메이션 폴리싱
- [ ] 완료 체크 애니메이션 세밀 조정 (0.3s ease, 원 채워짐 + 체크마크)
- [ ] 상세 패널 슬라이드인/아웃 (0.25s ease)
- [ ] 리스트 전환 시 페이드 트랜지션
- [ ] 리마인더 삭제 시 fade-out 애니메이션
- [ ] 스마트 리스트 건수 변경 시 숫자 트랜지션
- [ ] 모달 열기/닫기 애니메이션 (fade + scale)

### 8-4. UX 디테일
- [ ] 빈 상태 (Empty State) 안내 메시지 + 일러스트
- [ ] 삭제 확인 다이얼로그 (리스트 삭제, 리마인더 삭제)
- [ ] 키보드 단축키: Enter (리마인더 추가), Escape (취소/패널 닫기)
- [ ] 키보드 단축키: Tab (들여쓰기 → 하위작업 변환)
- [ ] 리스트 삭제 시 소속 리마인더 일괄 삭제 확인
- [ ] 에러 상태 처리 (API 실패 시 토스트 알림)
- [ ] 로딩 상태 표시 (스켈레톤 UI 또는 스피너)
