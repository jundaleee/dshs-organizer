# Study Organizer (Sorganizer)

자기주도학습 워크벤치 — 단일 HTML 파일(`index.html`)로 동작하는 개인용 웹앱. IIFE로 감싼 바닐라 JS, 프레임워크 없음, 빌드 스텝 없음.

> 이 문서는 다음에 이 코드를 이어받을 AI 에이전트를 위해 쓰였음. 아키텍처, 데이터 모델, 이번 세션에 추가된 기능, 알려진 트레이드오프, 남은 작업을 최대한 상세히 적어둠.

## 사용법 / 배포

**https://jundaleee.github.io/dshs-organizer/** 로 접속.

- 이 저장소는 브랜치가 **`claude/jundal-study-organizer-migration-3z0jb8` 단 하나뿐**이고(`main` 없음), GitHub Pages가 이 브랜치를 소스로 자동 배포함. 이 브랜치에 푸시하면 GitHub Actions("pages-build-deployment")가 돌고 약 30~40초 안에 `jundaleee.github.io/dshs-organizer/`에 반영됨. 별도로 머지하거나 브랜치를 바꿀 필요 없음 — **이 브랜치가 곧 프로덕션**.
- 데이터는 브라우저 `localStorage`(`organizer-data-v2` 키)에 저장됨. 계정 로그인이 아니라 브라우저에 묶인 저장이라 다른 브라우저/기기/시크릿 모드에서는 안 보임. **설정 → 데이터**에서 내보내기/가져오기로 기기 간 백업.
- 이 저장소는 **공개**(교사 이름·시간표가 URL을 아는 사람에게 보일 수 있음, 검색엔진 노출은 안 됨). 실제 사용자 학습 기록은 로컬에만 있어 안전. Classroom 실데이터는 별도 **비공개** 저장소(`jundaleee/dshs-organizer-data`)에 있음 (아래 참고).

## 코드 구조 한눈에 보기

`index.html` 하나에 `<style>` 블록과 `<script>` 블록이 전부 들어있음(3900줄 안팎). 스크립트는 최상위 IIFE 하나(`(function(){ "use strict"; ... })();`)로 감싸져 있고 대략 이 순서로 구성됨:

1. 과목/교사/시간표 상수 (`CATS`, `TIMETABLE`, `ROTATIONS`, `TEACHER_LIST`)
2. `state` 객체 + `buildSkeleton()` (데이터 모델 초기값)
3. 우선순위/로테이션 계산 유틸
4. `localStorage` 저장/로드 (`loadData`/`persist`, API 키/GitHub 토큰/학생 이름 별도 키)
5. 아이콘(`icon(name)`, 인라인 SVG path 모음)
6. `NAV_ITEMS`, **렌더 시스템**(`render()`, 스크롤 체인, 사이드바/바텀내브)
7. 홈 화면(`renderHome`, 과목 박스)
8. 각 페이지 렌더 함수(`renderTasksPage`, `renderAssignmentsPage`, `renderSchedulePage`, `renderMaterialsPage`, `renderCityPage`)
9. 도시(City) 3D 씬 (three.js, `CITY3D` 네임스페이스)
10. 망각의 시민(spaced-recall, 과목당 한 명), 완료 피드백, 아카이브 로그(append-only 원자료 — 아카이브 *탭*은 없어졌지만 로그는 핵심 데이터)
11. 이벤트 위임 디스패처(`document.body.addEventListener('click', ...)`, `data-action` 기반)
12. `init()` — `localStorage`에서 데이터 로드 후 `render()`, Classroom 동기화, 자동 망각의 시민 생성

**렌더 패턴**: 상태가 바뀌면 항상 `render()`를 호출하고, `render()`는 매번 `#app`(`.main-inner`)의 `innerHTML`을 완전히 다시 씀. 개별 DOM diff 없음 — React 없이 "매번 문자열로 새로 그리기" 방식. 클릭/입력은 전부 `document.body`에 위임된 리스너가 `[data-action]`, `[data-key]`, `[data-id]` 등 `data-*` 속성을 읽어서 처리(`switch(el.dataset.action)`).

## 스크롤 내비게이션 (이번 세션에 재구현)

**중요한 배경**: 처음엔 "스크롤하면 다음 탭으로 넘어간다"를 휠 이벤트로 `state.view`를 통째로 바꿔치기하는 방식(가짜 스크롤, 실제로는 탭 전환을 흉내만 냄)으로 구현했다가 사용자에게 명시적으로 거부당함("너는 그냥 스크롤이 되는 것처럼 가장한 거지"). 지금 구현은 **진짜 네이티브 브라우저 스크롤**을 씀:

- `SCROLL_CHAIN = ['home','tasks','assignments','schedule','materials','city']` — **홈을 포함한 여섯 섹션 전부**가 항상 `<section class="scroll-sec" id="sec-{view}">...</section>`로 **한 번에 이어 붙여서** `#app.innerHTML`에 들어감(`render()`는 이제 조건 분기 없이 매번 이 여섯 개를 전부 그림). 실제로 하나의 긴 페이지가 되고, 스크롤은 브라우저 네이티브 스크롤 그대로 — 콘텐츠를 갈아치우는 트릭이 전혀 없음.
- **홈도 체인의 일부**: `NAV_ITEMS`의 모든 뷰가 정확히 `SCROLL_CHAIN`과 1:1 대응이라 `chainModeActive`는 사실상 항상 `true`. 데스크톱 와이드 화면(`isWideScreen()`, ≥1180px)에서는 홈 우측에 **살아있는 3D 도시 미리보기**가 계속 떠 있음(`.home-split`/`.home-city`, `renderHome()`이 `isWideScreen()`일 때만 그 마크업을 포함). 화면을 조금 내리면 진짜 도시 섹션이 이어서 나오는 구조.
  - **여기서 실제로 겪은 버그**: 스크롤 체인을 도입하면서 `mountCity3D()` 호출 조건을 `chainModeActive`로 바꿨는데, 그때 홈이 체인에 안 들어가 있어서 `state.view==='home'`일 땐 이 조건이 거짓 → 미리보기가 영영 마운트 안 됨 → "도시가 사라졌다"는 사용자 리포트로 이어짐. **1차 시도로 미리보기 자체를 삭제**했다가("어차피 스크롤하면 도시 나오니까 중복이다") 사용자에게 "누가 맘대로 없애래, 다시 돌려놔"라며 명확히 거부당함 — 버그가 나면 그 기능을 지워서 회피하지 말고, 기능은 유지한 채 근본 원인을 고칠 것.
  - **최종 구조**: 홈 미리보기와 도시 섹션은 **서로 다른 id**를 가진 슬롯(`#city3dSlotHome` / `#city3dSlot`)이다 — 홈이 체인에 포함된 뒤로는 둘 다 항상 동시에 DOM에 존재하기 때문에, 같은 id를 쓰면 `getElementById`가 앞쪽(홈) 것만 찾아 도시 섹션 쪽이 영영 비어버리는 새 버그가 생김. 3D 캔버스(`CITY3D.host`)는 하나뿐이고, `pickCityHostSlot()`이 `state.activeSection==='home'`이면 홈 슬롯을, 아니면 도시 섹션 슬롯을 골라 그쪽으로 옮겨 끼운다. `updateActiveSectionFromScroll()`이 활성 섹션이 `home`/`city` 사이를 넘나들 때마다 `mountCity3D()`를 다시 불러 캔버스를 옮기고, 렌더 루프는 `activeSection`이 `home` 또는 `city`일 때만 돌아간다. **교훈**: `getElementById`로 찾는 슬롯 id를 두 군데에서 동시에 쓰면 안 됨 — 첫 번째로 찾은 것만 마운트되고 나머지는 빈 채로 남음. 새 슬롯을 추가할 땐 반드시 별도 id를 주고 `pickCityHostSlot()`류의 선택 로직에 등록할 것.
- **스크롤스파이**: IntersectionObserver 안 씀(다중 교차 판정이 모호해서). 대신 `updateActiveSectionFromScroll()`이 각 섹션의 `getBoundingClientRect().top`을 순서대로 훑어서, 뷰포트 위에서 `SCROLL_TRIGGER_LINE`(140px)을 넘어간 마지막 섹션을 "지금 보는 중"(`state.activeSection`)으로 판정. `window`의 `scroll` 이벤트(`{passive:true}`) + `requestAnimationFrame` 쓰로틀로 호출됨.
- 사이드바/바텀내브의 `.nav-item.active`는 **전체 리렌더 없이** `updateNavActiveClasses()`가 DOM에서 직접 클래스만 토글. 스크롤 중 매 프레임마다 `render()`를 다시 부르면 무거워지니까 의도적으로 분리함.
- **도시 3D 렌더 루프**: 체인 모드일 땐 `mountCity3D()`가 매 렌더마다 `#city3dSlot`에 3D 캔버스 호스트를 재장착하지만, `requestAnimationFrame` 루프(`startCityLoop`/`stopCityLoop`)는 `updateActiveSectionFromScroll()`이 `best==='city'`일 때만 켜고 그 외엔 끔 — 도시가 화면 밖에 있을 때 GPU를 계속 돌리지 않기 위함.
- **사이드바에서 클릭**(`goView` 액션): 이미 체인 모드 안에 있으면(`chainModeActive`) 리렌더 없이 `sec-{target}.scrollIntoView({behavior:'smooth'})`만 실행. 홈에서 체인 섹션으로 처음 들어갈 땐 `pendingScrollTarget`을 세팅한 뒤 전체 렌더 → 렌더 후 그 섹션으로 **즉시(스무스 아님)** 점프.
- **데이터만 바뀐 리렌더(체크박스 클릭 등)의 스크롤 위치 보존**: 리렌더 직전에 `현재 활성 섹션 top 기준 상대 오프셋(window.scrollY - el.offsetTop)`을 재두고, 리렌더 후 같은 섹션의 새 오프셋에 그 상대값을 더해 `window.scrollTo`로 복원. 위쪽 섹션 높이가 바뀌어도(할 일 하나 체크해서 목록이 줄어드는 등) 보고 있던 위치가 안 튀게 하기 위함.
- 도시 섹션만 폭을 넓게 쓰도록(`sec-city`) CSS에서 `.main-inner.chain-mode{max-width:none}` + 각 `.scroll-sec{max-width:720px;margin:0 auto}` (도시만 `max-width:1560px`) 구조로 처리 — 컨테이너 자체의 폭 제한을 풀고 섹션마다 다시 좁히는 방식.

- **오버레이만 여닫을 땐 본문을 다시 안 그림**: 스크롤 체인 때문에 `render()` 한 번이 항상 여섯 섹션 전부를 새로 만든다(측정 ~34ms, 데이터 양과는 거의 무관 — archiveLog 0건 33.7ms / 3000건 35.0ms). 그래서 설정·알림창처럼 본문이 안 바뀌는 동작은 `renderOverlaysOnly()`로 분리했다(0.5ms). **본문 데이터가 바뀌는 액션에는 절대 쓰지 말 것** — 화면이 갱신되지 않는다.
- **접근성**: 아이콘만 있는 버튼은 스크린리더에서 "버튼"으로만 읽히므로, 렌더 끝에서 `applyA11yLabels()`가 `title`을 `aria-label`로 옮기고 title이 없는 것들(`.modal-close`, 체크 버튼, 벨, 설정)엔 이름을 지어준다. 호출부 20곳을 고치는 대신 한 번에 훑는 방식이라, **새 아이콘 버튼을 추가할 땐 `title`만 달아두면 자동으로 라벨이 붙는다.** 클릭 대상은 대부분 진짜 `<button>`이라 키보드 조작은 원래부터 동작함(비버튼 클릭 요소는 사이드바 로고·시간표 칸 3종뿐).

이 부분을 건드릴 땐 반드시 Playwright로 **실제 마우스 휠 스크롤(`page.mouse.wheel`)** 을 흉내내서 `window.scrollY`가 연속적으로 바뀌는지, DOM 노드가 스크롤 중에 교체되지 않는지(예: 섹션에 임의 속성을 심어두고 스크롤 후에도 남아있는지 확인)를 검증할 것 — 겉보기 스크린샷만으로는 "가짜 스크롤"을 구분 못 함.

## 화면 구성 (NAV_ITEMS)

홈 → 할 일 → 과제 → 시간표 → 자료 → 도시 순. (아카이브 탭은 2026-10 제거) **선생님 탭은 이번 세션에 완전히 제거**(아래 참고).

- **홈**: 과목별 박스(수학과·지구과학·생명과학·화학·물리학·정보과학과·문과) — 각 박스 안에 그 과목 복습·자율학습·개인 학습 할 일이 마감 임박도 순으로 보이고 바로 체크 가능. 디데이+**오늘의 명언**이 **하나의 글래스 카드**에 세로 구분선으로 나뉘어 있음(`.dday-sw-row`). 데스크톱 와이드 화면에서는 우측에 살아있는 3D 도시 미리보기가 같이 뜸.
  - **오늘의 명언 카드**(`renderQuoteCard()`, 예전 스톱워치/뽀모도로 자리): 사용자가 준 "준혁을 위한 명언 100"(`QUOTE_BOOK`, 9개 장)을 **오전/오후마다 하나씩** 순환. `quoteSlot(d)` = `QUOTE_EPOCH`(2026-10-27)부터 지난 날수×2 + (12시 이후면 1) → `QUOTE_ROTATION[slot % n]`. 랜덤이 아니라 결정적이라 새로고침해도 같은 반나절엔 같은 명언. **8장 "지칠 때 위로"는 원문 안내("매일 보는 용이 아님")대로 순환에서 빼고**(`COMFORT_QUOTES`) "지칠 때" 버튼으로만 꺼내 봄(다음/돌아가기 버튼). 카드는 `refreshQuoteCard()`가 `outerHTML`만 갈아끼움 — 전체 `render()`를 안 불러서 다른 입력창 내용이 안 날아감. 탭을 열어둔 채 정오/자정을 넘기면 1분 간격 체크로 다음 명언으로 넘어감.
  - **박스 안 할 일을 길게 눌러서 삭제**: `.box-task-row`를 `TASK_LONGPRESS_MS`(550ms) 이상 누르고 있으면 화면 우하단에 휴지통이 뜸(`#taskTrashZone`, `showTaskTrash()`). 그 상태로 끌어다 놓으면 삭제. 휴지통 노출만 타이머로 게이팅하고 드래그 자체는 네이티브 HTML5 DnD — 새 드롭 존은 `dragover`/`drop` 핸들러에 조건을 추가하는 패턴을 따를 것.
- **할 일**: 수업 복습 · 자율 학습 · 개인 학습 통합 관리. 맨 위 "무엇이든 붙여넣기 → 자동 분류"(`classifyTasks()`)에 자유 텍스트를 넣으면 Claude가 review/self/personal로 분류해서 넣어줌. **문체 규칙**: 할 일 텍스트는 "~한다/~해야 한다"가 아니라 **"~하기"로 끝나는 키워드 중심의 짧은 동사형**(예: "영어단어 100개 암기하기")으로 쓰게 프롬프트에 박혀 있음(사용자 요청). 그 아래 "할 일 추가" 행은 `taskAddType`(`'review'`|`'personal'`, 저장 안 됨)로 **수업 과제/자율학습 탭 하나만 두고 그 아래 피커+입력+버튼 한 줄만 씀**(`addTaskUnified()`) — 예전엔 두 섹션이 따로 있었는데, 실제 저장되는 데이터 모델은 여전히 다르다(review는 특정 선생님에 묶인 teacher 항목이라 선생님 선택이 필수, personal은 선생님과 무관한 개인 할 일이라 과목 선택이 선택사항) — 그냥 같은 자리를 쓰는 두 입력 방식을 탭으로 고르게만 합친 것.
- **과제**: 마감일 기반 목록, 하루 가용 학습시간 대비 과부하 계산, Classroom 자동 동기화.
- **시간표**: 주간 시간표(선생님 로테이션 반영).
- **자료**: Classroom에서 온 공지/자료 (Classroom 동기화 섹션 참고). `pruneOldMaterials()`가 init마다 **자료는 "수학 학습지5. 삼각함수 심화2", 공지는 "작은 도서관"을 기점으로 그 항목 포함 그보다 오래된(`postedAt`이 이르거나 같은) 항목을 영구 삭제**(사용자 요청, 2026-10). 기준 항목이 한 번 지워지면 다음부턴 아무것도 안 함(멱등). `importedNoticeIds`에 id가 남아 있어서 재동기화해도 다시 안 들어옴.
- **도시**: 3D 시각화 (아래 "도시(3D)" 참고).
- **설정**: 사이드바 왼쪽 아래 버튼 하나로 통합(예전엔 우상단에도 있었음, 제거함). 이름, Claude API 키, GitHub 토큰, 선생님 로테이션 수동 보정, 데이터 내보내기/가져오기.
- 우상단 버튼은 **설정이 아니라 알림 벨**(`renderTopbarMini`/`openNotifications`) — 아래 "알림" 참고.

## 이번 세션에 제거된 것

- **아카이브 탭 + 주간 리포트 (2026-10)**: "잘 안 쓴다"는 사용자 요청으로 `renderArchivePage`, `computeArchiveStats`, `exportArchiveLog`, `generateWeeklyReport`, 리포트 독/알림 버튼, 오늘의 학습기록(데일리 로그) 등 관련 코드·CSS·디스패처를 전부 삭제. **단 `archiveLog`/`logArchiveEvent`는 남김** — 도시 성장, 망각의 시민 생성, 완료 되돌리기가 이 원자료를 쓴다. `computeCalibration()`도 남김(완료 피드백 넛지 + 망각의 시민 프롬프트). 도시의 "졸업 앨범"(`state.cityView==='archive'`, `renderGraduationArchive`)은 이름만 비슷한 별개 기능이라 그대로 있음.
- **스톱워치/뽀모도로 (2026-10)**: 오늘의 명언 카드로 교체(위 "홈" 참고). `swMode`/`pomo`/`sw.target` 드래그 연결 전부 삭제.

- **선생님(Teacher) 탭 UI 전체**: `renderTeachersPage`, `renderTeacherDetail`, `teacherItemHtml`, 메모/정보 textarea, "꿀팁" 코너, 선생님 상세 화면의 OT-노트 AI 분류기(`otParse`), 선생님별 완료 항목 모달. **단, 데이터 모델(`state.data.teachers[key]`, `TEACHER_LIST`, `getTD()`, `CATS`)과 Classroom 동기화, 할 일 탭의 자동 분류기는 전부 그대로 유지** — 이 데이터를 여전히 자동으로 읽고 쓰기 때문에 마이그레이션이 필요 없었음. 홈 화면 박스, 도시 시각화, 아카이브 통계는 모두 이 데이터를 그대로 읽음.
- **설정의 "보고서 템플릿" 기능**: `TEMPLATES_KEY`, `DEFAULT_TEMPLATES`, 관련 CSS/디스패처 전부 삭제. (이후 생긴 "주간 리포트"와는 별개 기능 — 그것도 2026-10에 제거됨.)
- **BETA 뱃지**: 도시 탭이 처음 나왔을 때 붙였던 `beta:true`/`.beta-pill` 전부 제거.
- **테두리 스타일 UI**: `.city-graduating`처럼 색 테두리+틴트 배경으로 되어있던 요소를 앱 표준 글래스(`var(--glass)` + `backdrop-filter:blur(var(--blur))` + `var(--border)`)로 통일. "글씨 겉에 테두리 두르는 게 AI스럽다"는 사용자 피드백 반영 — 앞으로 새 UI를 추가할 때도 이 원칙 유지할 것(강조는 글래스 배경 차이/색상으로, 딱딱한 컬러 테두리로 하지 말 것).
- **네이티브 `<select>` 팝업이 흰 배경으로 뜨던 버그**: `.add-input`류로 닫힌 `<select>` 자체는 다크로 스타일링돼 있었지만, 그걸 눌러서 펼쳐지는 옵션 목록은 브라우저/OS가 직접 그리는 부분이라 일반 CSS로는 손이 안 닿아서 항상 흰 배경으로 떴다(실사용 스크린샷으로 발견). `:root`에 `color-scheme: dark;` 한 줄 추가로 해결 — 이 선언이 있으면 select 팝업·날짜 picker·스크롤바 같은 브라우저 기본 UI 전체가 다크로 그려짐. 이 앱은 라이트 모드가 아예 없으니 새로 추가하는 네이티브 폼 컨트롤도 이 선언 덕에 자동으로 맞춰짐 — 개별 컴포넌트마다 따로 손볼 필요 없음.

## 간격 반복 스케줄러 — "언제"는 알고리즘, "무엇"은 Claude

학습 엔진의 핵심. **복습 시점 결정은 LLM에서 완전히 떼어냈다.**

- `scheduleNextReview(item, rating)` — SM-2 계열. 각 복습 항목이 `ease`(기본 2.3, 1.3~2.8) · `interval`(일) · `srReps` · `dueAt` · `ratingHistory`를 들고 다닌다. 완료 시 자기평가 등급으로 다음 복습일을 계산:
  - `AGAIN` → 0.5일, ease −0.20, 반복 횟수 리셋
  - `HARD` → 간격 ×1.2, ease −0.15
  - `GOOD` → 간격 ×ease (표준 곡선: 1 → 2.3 → 5.3 → 12.2 → 28일)
  - `EASY` → 간격 ×ease×1.3, ease +0.15
- `reviveDueRecall()` — 앱을 열 때 `dueAt`이 지난 항목을 `done=false`로 되돌려 **도시에 다시 등장**시킨다. `createdAt`도 그때로 갱신해서 도시의 경과일이 "돌아온 시점"부터 세어진다. 졸업 앨범은 teacher/personal 완료 항목만 다루므로 이 부활에 영향받지 않는다.
- `maybeAutoGenerateRecall()` — 아래 "망각의 시민" 참고. 시작할 때 `reviveDueRecall()`도 다시 돌려서, 탭을 열어둔 채 예정일이 지나도 그 순간 바로 시민이 돌아온다.
- 생성 프롬프트도 이 분업을 명시한다 — "복습 시점은 네가 정하지 않는다, 아직 아무도 다루지 않은 내용에만 집중해라".

**이걸 건드릴 때 주의**: `ratingHistory`는 캘리브레이션 계산의 유일한 원천이므로 절대 잘라내지 말 것.

## 캘리브레이션 — 자기평가를 그대로 믿지 않기

항목이 반복해서 돌아오는 구조가 생긴 뒤에야 계산 가능해진 지표. `computeCalibration()`이 `ratingHistory`의 연속쌍을 훑어서, **GOOD/EASY로 평가한 직후 다음 노출에서 AGAIN/HARD로 떨어진 횟수**를 센다 = 과신(overconfidence). 과목별로도 집계하되 표본 3개 미만은 판단 보류. 학생에게는 완료 피드백 창의 넛지로만 보이고, 나머지는 망각의 시민 생성 프롬프트에 비공개 신호로 들어간다.

완료 피드백의 자유 텍스트(`feedbackNote`)도 감상("더 남기고 싶은 말")이 아니라 **파인만식 자기설명 요구**("방금 이해한 걸 네 언어로 설명해봐")로 바뀌었다. 여기서 막히면 아직 모른다는 신호이고, 쌓인 설명 자체가 나중에 복습 자료가 된다.

## 망각의 시민 (spaced-recall AI 기능) — 2026-10 재설계: 과목당 한 명

**배경**: 예전엔 복습 항목 하나 = 시민 하나였고 상한이 30명이라, 어느 순간 과포화돼서 사용자가 아예 안 하게 됐다. 사용자 요구: "정말 필요한 것만, 정말 망각되는 순간마다", "과목당 망각의 시민은 하나", "위급한 과목은 크고 붉게, 화난 것처럼", "머리 위 chat bubble에 할 일 목록 — 보통은 세부 지시보다 전체적으로 뭘 해야 하는지".

- **저장은 그대로, 보이는 단위만 과목**: `recall.tasks`의 항목은 여전히 하나씩 간격반복(`scheduleNextReview`)된다. `recallCitizens()`가 미완료 항목을 `recallSubjectKey()`(=`canonSubject`)로 묶어 **과목당 시민 하나** `{subject, boxKey, items, urgency, mood, days, color}`를 만든다.
- **상한**: `RECALL_SUBJECT_CEILING = 4`(동시에 돌아다니는 과목 수), `RECALL_ITEMS_PER_SUBJECT = 3`(말풍선 할 일 수). `consolidateRecallCitizens()`가 init마다 돌면서 **복습 이력이 없는 새 항목만** 과목당 3개·상위 4과목까지 남기고 덜어낸다 — 간격반복으로 돌아온 항목(`ratingHistory` 있음)은 절대 안 지움(그게 진짜 망각 시점이라서). 예전 데이터의 과포화도 이걸로 한 번에 정리됨.
- **급한 정도** `citizenUrgency(items)` (0~1): 방치 일수(×0.08, 최대 0.4) + 돌아온 항목의 지난 자기평가(AGAIN +0.35 / HARD +0.22 / 그 외 +0.12) + 생성 시점 망각 위험(`riskAtCreate`×0.3) + 모델이 `urgent`로 표시했으면 +0.3. `citizenMood()`: ≥0.6 `angry`, ≥0.3 `worried`, 그 외 `calm`. 문구는 `CITIZEN_MOOD_LABEL`.
- **언제 새로 만드나 — `forgettingCandidates()`**: `archiveLog` 최근 30일을 과목별로 모아 지수 망각곡선 `R = exp(-days / S)`, `S = 2·(1 + 0.5·min(횟수,8))·(약한 자기평가 있으면 0.6)`로 기억 유지율을 추정. **1일 이상 지났고 R < 0.7(`RECALL_RETENTION_THRESHOLD`)이며 아직 시민이 없는 과목만** 후보(수학·미분류 제외). 후보가 없으면 **API를 아예 안 부른다.** `maybeAutoGenerateRecall()`은 45분 간격 + 과목 상한 + 후보 유무를 다 통과해야만 `generateRecall()` 호출.
- **`generateRecall()`**: 후보 과목(최대 4개, 한 번에 최대 2과목 생성)과 그 과목들의 완료 이력·완료한 복습·과신율만 프롬프트에 넣는다. 응답 스키마는 과목 단위 `{"subject","boxKey","urgent","todo":[1~3개]}`. 프롬프트 규칙: 평소엔 "세포호흡 전체 흐름 머릿속으로 그려보기"처럼 **전체 방향**, urgent일 때만 약점을 짚되 여전히 한 줄, 문체는 "~하기". 코드가 다시 한 번 막는 것: 후보 밖 과목, 이미 시민이 있는 과목, 같은 과목 중복 원소, 수학, todo 4개째부터. 예전의 예비군(`recallReserve`, 오늘의 학습기록에서 넘어오던 후보)·태그(`RECALL_TAGS` 중 CONNECTION 등)는 새 생성에서 안 씀(데이터 필드는 호환용으로 남아 있음).
- **3D** (`buildCityScene`의 망각의 시민 블록): 시민 크기 `MOOD_LOOK` — calm 1.0 / worried 1.3 / angry 1.75배, 몸 색을 과목색에서 `RECALL_RED`로 0 / 0.45 / 0.82만큼 섞고 **emissive로 스스로 붉게 달아오르게**(조명 아래 틴트만으론 갈색으로 죽어서). worried/angry는 머리에서 붉은 김(`addHazard`)이 나고, angry는 느리게 쿵쿵 걸으면서(`stomp`) 좌우로 몸을 흔든다.
- **말풍선**: `.city3d-bubbles` HTML 오버레이에 `cityBubbleHtml(c)` 버튼을 깔고, `placeCityBubbles()`가 매 프레임 머리 위치를 `Vector3.project()`로 화면 좌표로 바꿔 `transform`만 갱신(캔버스 가장자리에선 안쪽으로 밀어 넣음, 크기는 첫 측정값 캐시 — 매 프레임 `offsetWidth` 읽으면 리플로우). angry 말풍선은 빨간 배경 + 가끔 흔들림(`prefers-reduced-motion`이면 정지). 홈 미리보기·모바일에서는 첫 줄만. 말풍선/시민을 누르면 그 과목 패널(`renderCityInspectModal`의 `recallSubject` 분기)이 열려서 할 일을 하나씩 완료/삭제.
- **되돌리기**: "필요 없음"으로 지운 항목은 `lastDeletedRecall`에 한 건 기억 → 패널과 도시 목록에 "되돌리기" 버튼(`undoDeleteRecall`). 같은 과목에 할 일이 남아 있으면 삭제해도 패널이 안 닫힌다.
- 도시 섹션 목록도 과목 단위(`citizenGroupHtml`) — 급할수록 붉은 테두리/틴트.
- **JSON 파싱 복구 로직** (이번 세션에 두 번 고침): `parseModelJsonArray(raw)`가 (1) 전체 문자열 파싱 → (2) `[`...`]` 슬라이스 파싱 → (3) 그래도 실패하면 `recoverJsonObjects(s)`로 **문자열 리터럴 상태와 `{}` 중첩 깊이를 직접 추적**하면서 개별 객체를 하나씩 파싱, 실패한 것만 건너뜀. 처음엔 이 복구 로직이 `if(닫는 ] 발견됨)` 안에만 있어서 `max_tokens`를 넘겨 응답이 중간에 끊긴 경우(닫는 `]`가 아예 없음)엔 작동을 안 했음 — `j`(닫는 괄호 위치)를 못 찾으면 문자열 끝까지 스캔하도록 고쳐서 해결. `generateRecall()`의 `max_tokens`도 2000→4000으로 올림. **이 종류의 버그를 또 만들지 않으려면**: 모델 응답을 파싱하는 곳은 항상 "부분적으로 유효한 데이터를 최대한 살리기" 전략을 쓰고, 하나라도 실패하면 전체를 버리는 코드를 넣지 말 것.

## 완료 피드백 (Completion Feedback)

과제/자율학습/망각의 시민을 완료하면(`completeItem`/`completePersonalTask`/`completeRecall`) **자동으로 대화창이 뜸** (`openCompletionFeedback`) — 체크만으로는 "제대로 이해하고 끝냈는지 대충 끝냈는지" 구분이 안 되기 때문.

**화면을 막지 않는 대화창(`.feedback-dock`)이다.** 오른쪽 아래에 떠 있고 뒤쪽은 그대로 조작할 수 있다. 완료할 때마다 모달이 흐름을 끊으면 결국 아무 생각 없이 닫아버리게 되기 때문. 그래서 `state.modal`에 얹지 않고 **`state.feedbackTargetId` 하나로만 생사가 결정된다** — 설정이나 알림창을 열어도 후기 대화창은 그대로 살아있어야 하므로. (모달 체인에 넣으면 다른 모달을 여는 순간 통째로 사라진다.)

화면을 안 막는 만큼 답하는 도중 다른 걸 클릭해 리렌더가 날 수 있어서, `captureFeedbackDraft()`/`restoreFeedbackDraft()`가 쓰던 설명을 보존한다. 단 `data-target`을 비교해서 **그 사이 다른 항목을 완료했으면 초안을 버린다** — 남의 항목 설명이 딸려가면 안 되니까.

**실제로 겪은 버그 — 등급 버튼이 곧 제출이었던 문제**: 원래는 등급 버튼(거의 기억 안 남/가물가물했음/잘 기억남/완벽했음)을 누르는 순간 바로 제출·종료됐다. 완료 후 설명을 쓰던 중 먼저 등급부터 고르려고 버튼을 눌렀는데 그 즉시 대화창이 닫히면서 쓰던 텍스트가 그대로 날아가는 걸 실사용 중 겪었다. **지금은 2단계로 분리했다**: `selectFeedbackRating(rating)`은 `state.feedbackSelectedRating`만 바꾸고 대화창을 안 닫는다(선택된 버튼은 파란색으로 하이라이트). 실제 반영은 별도의 "제출" 버튼(등급을 고르기 전엔 `disabled`)을 눌러야 `submitCompletionFeedback()`이 실행된다. **자기평가 선택과 자유 서술을 동시에 요구하는 UI를 다시 만들 때는 반드시 "고르기"와 "확정"을 분리할 것** — 버튼 클릭이 클릭 즉시 제출·종료로 이어지면 안 됨.

**되돌리기(실행취소)**: 그래도 실수는 생긴다(엉뚱한 항목을 완료했거나, 등급을 잘못 누르고 이미 제출해버린 경우 등). `lastCompletion`에 가장 최근 완료 1건의 스냅샷(완료 직전 원본 객체)을 담아뒀다가 `undoLastCompletion()`으로 통째로 되돌릴 수 있다 — 알림 벨(🔔) 안에 "마지막 완료 취소" 섹션으로 노출됨. 여러 단계 실행취소는 지원 안 함(가장 최근 한 건만). `archiveLog`에서도 해당 항목을 지우는데, 이건 "append-only 원칙"에 대한 의도적 예외다 — 그 원칙은 정상적으로 쌓인 기록을 함부로 편집하지 말라는 뜻이지, 오조작으로 생긴 항목까지 영구 보존하라는 뜻은 아니라고 판단함. **복습(recall) 항목을 되돌릴 땐 `Object.assign`으로 병합하면 안 됨** — 스냅샷 시점엔 없던 필드(`recallRating` 등)가 기존 객체에 남아버린다. 배열에서 인덱스를 찾아 스냅샷 객체로 통째로 교체해야 깨끗하게 지워진다(직접 겪고 고친 버그).

- **Anki 스타일 4단계 자기평가**: `RECALL_RATINGS = {AGAIN:'거의 기억 안 남', HARD:'가물가물했음', GOOD:'잘 기억남', EASY:'완벽했음'}`
- 선택지 아래 자유 텍스트(`feedbackNoteInput`, 선택)도 받음.
- `submitCompletionFeedback(rating)`이 `findAnyCompletedItem(id)`(teachers/personal/recall 완료 배열 세 군데를 id로 뒤져서 찾는 헬퍼, 실제 객체 참조 반환)로 대상을 찾아 `item.recallRating`/`item.feedbackNote`/`item.feedbackAt`을 채우고, **같은 id의 `archiveLog` 항목에도 `rating`/`note`를 동기화**함.
- "그냥 넘어가기"(`skipCompletionFeedback`)로 건너뛸 수 있음 — 강제 아님.
- 이 값들이 `archiveLog`를 통해 다음 망각의 시민 생성(망각곡선 후보 선정 + 프롬프트)에 그대로 들어감.

## 아카이브 로그 (append-only 원자료)

아카이브 *탭*과 주간 리포트는 2026-10에 제거됐지만 원자료는 남아 있다. **핵심 원칙**: `state.data.archiveLog`를 절대 편집하지 않고, 요약은 매번 여기서 다시 계산.

- `logArchiveEvent(entry)`: `completeItem`/`completePersonalTask`/`completeRecall` 끝에서 호출. 엔트리 모양: `{id, ts, createdAt, subject, subjectKey, kind, text, attempts?}` — `rating`/`note`는 완료 피드백 제출 시 같은 id를 찾아서 채워넣음.
- 쓰는 곳: `cityGrowth()`(도시 성장), `forgettingCandidates()`/`generateRecall()`(망각의 시민), `recentlyActive()`, 졸업 앨범의 복습 기록.

## 알림 (Notification Bell)

우상단 버튼이 설정에서 알림 벨로 바뀜(`renderTopbarMini`, `computeNotifications()`).

- **의도적으로 좁은 범위**: 디데이가 정확히 D-7일 때만, 과제 마감이 정확히 3일 전/1일 전일 때만 알림. 그 외엔 조용함(사용자 요구사항 원문: "그 외엔 조용히 아무것도 안 뜸").
- `renderNotificationsModal()`: 알림 목록 + 마지막 완료 되돌리기.
- `.notif-badge`로 벨 위에 알림 개수 표시.

## 도시(City) — 3D 시각화

`CITY3D` 네임스페이스에 vendored three.js(OrbitControls 포함) + 커스텀 GLB 에셋(Kenney 에셋 병합)으로 만든 3D 씬. 수업 과제 = 도로 위 자동차, 자율학습 = 주거지 집. 방치 일수(`createdAt` 기준)에 따라 차는 3단계, 집은 4단계로 상태가 나빠지고(연기→고장/화재→붕괴), 완료 처리하면 수리차/소방차 연출 후 정상으로 복귀. 완료된 항목은 그 주가 끝날 때까지 "졸업 예정"으로 도시에 남아있다가 다음 주 월요일에 졸업 앨범(`renderGraduationArchive`)으로 넘어감. 새 데이터 스키마 없이 기존 `teachers[key].review/self`, `personal.tasks`, 각각의 `completed` 배열을 그대로 읽는 뷰 레이어 — 자세한 설계 배경은 `/root/.claude/plans/mighty-hatching-dove.md`(최초 기획 문서, city-of-brain 분기 전) 참고.

**중요**: 3D 캔버스 호스트(`CITY3D.host`, `#city3dSlot`에 장착됨)는 `#app.innerHTML`이 갈아엎어질 때마다 `mountCity3D()`가 매번 새로 생긴 슬롯에 재장착함(호스트 자체는 재사용, DOM에서 옮기기만 함). 렌더 루프 시작/정지는 스크롤스파이가 도시 섹션이 보일 때만 관리함(위 "스크롤 내비게이션" 참고).

**성장 레이어 (Phase 4에서 구현)**: 도시가 손실 프레이밍(방치→붕괴)만 갖고 있으면 "안 하면 벌 받는 곳"이 된다. 그래서 `cityGrowth()`가 `archiveLog.length`(append-only라 절대 줄지 않음)로 성장 단계(12개당 1레벨, 최대 10)를 계산하고, 빈 구획의 **녹지 밀도(0.30→0.92)와 나무 크기가 그에 비례해 영구적으로 증가**한다. 며칠 쉬어도 이미 심긴 나무는 사라지지 않는다. `citySignature()`에 성장 레벨이 들어가 있어 레벨이 오르면 씬이 다시 지어진다. 도시 섹션 맨 위에는 `renderCityGrowthBar()`가 누적 총량과 다음 레벨까지 남은 개수를 보여준다.

위험 단계의 문구도 전부 바꿨다 — '집이 무너짐/완전히 고장남' 같은 재산 피해 표현 대신 **'기억에서 거의 지워짐'**처럼 *기억이 흐려지는 중*이라는 실제 의미로 읽히게 했다. 연기·불은 벌이 아니라 망각 곡선의 시각화다. 3D 비주얼 자체는 주의를 끄는 신호로 유효하므로 유지.

**아직 안 한 것 (Wilson/Tao 제안)**: 과목별 구역이 서로 단절돼 있어 "지식은 연결돼 있다"는 감각을 못 준다. 수학 구역과 물리 구역을 잇는 다리 같은 걸로 `CONNECTION` 태그와 맞물리게 하는 안이 남아 있음.

**보류 중 (원래 Phase 4 논의, 일부만 착수)**: 사용자가 "도시가 단순 시각화라 2~3년 보면 지루해질 것 같다, 교육학적으로 더 설계할 방법을 고민해달라"고 요청함. 논의만 하고 아직 방향을 정하지 못한 상태 — 다음에 이어받으면 이 부분에 대한 제안(자기평가 연동 성장 시스템, 누적 도시 성장, 마일스톤 이벤트, 처벌보다 성장 프레이밍 등)을 먼저 사용자와 확정하고 구현할 것.

## 데이터 구조 (localStorage, `organizer-data-v2` 키)

```json
{
  "teachers": {
    "카테고리|과목|교사이름": {
      "review": [ { "id": "", "text": "", "createdAt": 0, "reps": 0, "retry": false } ],
      "self":   [ { "id": "", "text": "", "createdAt": 0 } ],
      "tips":   [],
      "completed": [ { "id": "", "text": "", "corner": "review|self", "completedAt": 0,
                        "recallRating": "AGAIN|HARD|GOOD|EASY", "feedbackNote": "", "feedbackAt": 0 } ],
      "memo": "", "info": ""
    }
  },
  "assignments": [ { "id": "", "title": "", "dueDate": "YYYY-MM-DD", "estHours": 0, "tag": "", "done": false, "createdAt": 0, "source": "manual", "link": null } ],
  "notices": [ { "id": "", "type": "notice", "title": "", "tag": "", "postedAt": "", "snippet": "", "link": null } ],
  "personal": {
    "tasks":     [ { "id": "", "text": "", "createdAt": 0, "boxKey": null } ],
    "completed": [ { "id": "", "text": "", "completedAt": 0, "boxKey": null, "recallRating": "", "feedbackNote": "", "feedbackAt": 0 } ]
  },
  "dailyCapacity": 5,
  "importedClassroomIds": [],
  "importedNoticeIds": [],
  "ddays": [ { "id": "", "name": "", "date": "YYYY-MM-DD", "hidden": false } ],
  "recall": {
    "tasks": [ { "id": "", "subject": "", "text": "", "tag": "RECALL (새 항목은 항상 RECALL)",
                  "boxKey": null, "minutes": 0, "done": false, "createdAt": 0, "completedAt": 0,
                  "urgent": false, "riskAtCreate": 0.0, "fromRequest": null,
                  "recallRating": "", "feedbackNote": "",
                  "ease": 2.3, "interval": 0, "srReps": 0, "dueAt": 0,
                  "ratingHistory": [ { "at": 0, "rating": "GOOD" } ] } ],
    "lastGeneratedAt": 0
  },
  "archiveLog": [ { "id": "", "ts": 0, "createdAt": 0, "subject": "", "subjectKey": "", "kind": "", "text": "",
                     "attempts": null, "rating": "AGAIN|HARD|GOOD|EASY", "note": "" } ]
}
```

`boxKey`는 홈 화면 박스 중 하나(`math`/`sci-earth`/`sci-bio`/`sci-chem`/`sci-phys`/`cs`/`hum`) 또는 `null`. 교사/과목/시간표 로스터는 `CATS`, `TIMETABLE` 상수, 로테이션은 `ROTATIONS` 상수, 홈 박스 구성은 `BOXES` 상수 — 전부 `index.html` 안에서 직접 수정.

**중요**: `archiveLog`는 append-only 원자료이므로 절대 필터링/삭제하지 말 것. 통계가 필요하면 항상 여기서 다시 계산하는 함수를 만들 것(기존 데이터를 다른 곳에 복사해서 캐싱하지 말 것 — 원자료와 어긋날 위험).

## AI 기능 (Anthropic API, 브라우저 직접 호출)

두 곳에서 `fetch('https://api.anthropic.com/v1/messages', {...headers:{'x-api-key':..., 'anthropic-dangerous-direct-browser-access':'true'}})` 패턴을 씀 — `model:'claude-sonnet-5'`:

1. `classifyTasks()` — 할 일 탭 자동 분류
2. `generateRecall()` — 망각의 시민 생성 (망각곡선 후보가 있을 때만)

API 키는 `localStorage`(`organizer-anthropic-key`)에만 저장, 내보내기 백업에 안 들어감, 오직 위 두 기능에서만 쓰임. `modelText(data)`로 텍스트 추출 후 `parseModelJsonArray`로 파싱.

## Classroom 자동 동기화 (과제 + 공지 + 자료)

Gmail Classroom 알림을 감지해서 앱에 반영. 실동기화 데이터는 비공개 저장소 `jundaleee/dshs-organizer-data`의 `data/assignments-sync.json`에 있음(공개 저장소에 실제 과제 내용이 노출되는 걸 막기 위해 분리함).

- **클라이언트(앱)**: 앱 열릴 때, 그리고 과제 탭 "Classroom 동기화" 버튼 클릭 시 해당 JSON을 읽어와 병합. 기한 있는 항목 → 과제 탭, 기한 없는 항목(공지/자료 등) → 자료 탭. `id`로 중복/재추가 방지.
- **Gmail → 저장소 쓰기**(`tools/classroom-sync.gs.js`, Google Apps Script): Gmail을 읽어서 비공개 저장소에 커밋. 설정법은 파일 맨 위 주석 참고 (요약: script.google.com에 붙여넣기 → 스크립트 속성에 `ANTHROPIC_API_KEY`/`GITHUB_TOKEN` 등록 → `syncClassroom` 수동 1회 실행 → 시간 트리거 등록).
- **앱의 읽기 전용 GitHub 토큰**: `dshs-organizer-data` 저장소 하나에 `Contents: Read-only` fine-grained PAT 발급 후 **설정 → GitHub 동기화 토큰**에 등록.

## 검증 방법 (이 세션에서 쓴 워크플로)

- **문법 체크**: `node -e "new Function(require('fs').readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/g).map(s=>s.replace(/<\/?script>/g,'')).join('\n'))"`
- **로컬 서빙**: `python3 -m http.server <port>` (백그라운드로 띄우고 `curl`로 200 확인)
- **Playwright**: `NODE_PATH=/opt/node22/lib/node_modules node <script>.js`, `chromium.launch({executablePath:'/opt/pw-browsers/chromium', args:['--use-gl=angle','--use-angle=swiftshader','--enable-unsafe-swiftshader']})` (WebGL 필요한 3D 도시 화면 때문에 SwiftShader 소프트웨어 렌더러 사용).
- 스크롤 관련 기능은 반드시 `page.mouse.wheel()`로 실제 휠 스크롤을 흉내내서 검증 — `window.scrollTo()` 프로그래매틱 점프만으로는 "진짜 스크롤인지 가짜 탭 전환인지" 구분이 안 됨.

## 배포 워크플로

```
git add index.html
git commit -m "..."
git push origin claude/jundal-study-organizer-migration-3z0jb8
```
푸시 후 30~40초면 GitHub Pages에 반영됨. 별도 빌드/PR/머지 불필요 — 이 브랜치가 그대로 프로덕션.

## 남은 작업 / 다음 단계 후보

- **도시 Phase 4 (교육학적 재설계)**: 위 "도시(3D)" 섹션 참고. 사용자와 방향을 먼저 확정할 것.
- **PWA 오프라인 캐싱**: `manifest.json`은 있음 — service worker 추가하면 오프라인 지원 가능.
- **과목별 학습 모델 고도화**: 현재 수학/물리만 반복 풀이 가중치(`isRepetitionSubject`) 적용.
- 기능 하나를 제거/추가할 때마다(예: 선생님 탭, 아카이브/리포트 제거) **그 기능을 언급하는 다른 텍스트(설정의 설명 문구, 이 README)도 같이 찾아서 고칠 것**. grep으로 관련 문자열을 검색하는 습관을 들일 것.
