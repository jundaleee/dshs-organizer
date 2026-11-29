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
4. `localStorage` 저장/로드 (`loadData`/`persist`, GitHub 토큰/학생 이름 별도 키)
5. 아이콘(`icon(name)`, 인라인 SVG path 모음)
6. `NAV_ITEMS`, **렌더 시스템**(`render()`, 스크롤 체인, 사이드바/바텀내브)
7. 홈 화면(`renderHome` — 디데이·명언 + `renderAssignmentsBlock` 과제 목록)
8. 각 페이지 렌더 함수(`renderSchedulePage`, `renderMaterialsPage`, `renderCityPage`)
9. 도시(City) 3D 씬 (three.js, `CITY3D` 네임스페이스)
10. 아카이브 로그(append-only 원자료 — 과제 완료 기록, 도시 성장의 근거)
11. 이벤트 위임 디스패처(`document.body.addEventListener('click', ...)`, `data-action` 기반)
12. `init()` — `localStorage`에서 데이터 로드 후 `render()`, Classroom 동기화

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

홈(과제) → 자료 → 시간표 → 도시 순. (아카이브 탭은 2026-10 제거, **할 일 탭·과제 탭은 2026-11 제거** — 과제는 홈으로 합쳐짐, **시간표는 자료 아래로**) **선생님 탭은 완전히 제거**(아래 참고). 과제/자료 화면의 'Classroom 마지막 확인 N시간 전' 경고 줄도 2026-11 제거(수동 동기화 결과 메시지만 남음).

- **홈 = 과제가 메인**: 디데이+**오늘의 명언**이 **하나의 글래스 카드**에 세로 구분선으로 나뉘어 있고(`.dday-sw-row`), 그 아래(예전 과목 박스 자리)에 과제 전체 목록(`renderAssignmentsBlock()` — 마감 타임라인, 추가 폼, 마감일순/가성비순, 각 행에 **마감 날짜 + D-day**, Classroom 동기화). 데스크톱 와이드 화면에서는 우측에 살아있는 3D 도시 미리보기가 같이 뜸. 과제를 완료하면 `doneAt`을 찍고 `archiveLog`에 `kind:'assignment'`로 남긴다(도시 녹지 성장·망각의 시민 생성이 이 로그로 돈다). 완료를 취소하면 그 로그도 지운다.
  - **오늘의 명언 카드**(`renderQuoteCard()`, 예전 스톱워치/뽀모도로 자리): 사용자가 준 "준혁을 위한 명언 100"(`QUOTE_BOOK`, 9개 장)을 **오전/오후마다 하나씩** 순환. `quoteSlot(d)` = `QUOTE_EPOCH`(2026-10-27)부터 지난 날수×2 + (12시 이후면 1) → `QUOTE_ROTATION[slot % n]`. 랜덤이 아니라 결정적이라 새로고침해도 같은 반나절엔 같은 명언. **8장 "지칠 때 위로"는 원문 안내("매일 보는 용이 아님")대로 순환에서 빼고**(`COMFORT_QUOTES`) "지칠 때" 버튼으로만 꺼내 봄(다음/돌아가기 버튼). 카드는 `refreshQuoteCard()`가 `outerHTML`만 갈아끼움 — 전체 `render()`를 안 불러서 다른 입력창 내용이 안 날아감. 탭을 열어둔 채 정오/자정을 넘기면 1분 간격 체크로 다음 명언으로 넘어감.
- **자료**: 과목별 탭(`subjectOfTag(tag)` — Classroom 수업 이름에서 과목 키워드 → 선생님 이름 순으로 과목을 찾고, 못 찾으면 수업 이름 그대로 한 탭). 과목을 눌러야 그 과목의 자료(왼쪽)·공지(오른쪽)가 열리고, 다시 누르면 닫힘(`state.matSubject`). 각 칸은 최근 8개만, 나머지는 "탭 늘리기".
- **할 일 탭 / 과목 박스 / AI 자동 분류 / 시간표의 '선생님 할 일 빠른 추가' (2026-11 제거)**: `renderTasksPage`, `classifyTasks`, `addTaskUnified`, 박스 드래그·길게 눌러 삭제(`#taskTrashZone`), `renderQuickAddModal`, `renderCompletedPersonalModal` 전부 삭제. `state.data.teachers[*]`·`personal` 데이터와 그 완료 기록은 저장소에 남아 있고 졸업 앨범·망각의 시민 이력으로만 읽힌다.
- **시간표**: 주간 시간표(선생님 로테이션 반영).
- **자료**: Classroom에서 온 공지/자료 (Classroom 동기화 섹션 참고). `pruneOldMaterials()`가 init마다 **자료는 "수학 학습지5. 삼각함수 심화2", 공지는 "작은 도서관"을 기점으로 그 항목 포함 그보다 오래된(`postedAt`이 이르거나 같은) 항목을 영구 삭제**(사용자 요청, 2026-10). 기준 항목이 한 번 지워지면 다음부턴 아무것도 안 함(멱등). `importedNoticeIds`에 id가 남아 있어서 재동기화해도 다시 안 들어옴.
- **도시**: 3D 시각화 (아래 "도시(3D)" 참고).
- **설정**: 사이드바 왼쪽 아래 버튼 하나로 통합(예전엔 우상단에도 있었음, 제거함). 이름, GitHub 토큰, 선생님 로테이션 수동 보정, 데이터 내보내기/가져오기.
- 우상단 버튼은 **설정이 아니라 알림 벨**(`renderTopbarMini`/`openNotifications`) — 아래 "알림" 참고.

## 이번 세션에 제거된 것

- **아카이브 탭 + 주간 리포트 (2026-10)**: "잘 안 쓴다"는 사용자 요청으로 `renderArchivePage`, `computeArchiveStats`, `exportArchiveLog`, `generateWeeklyReport`, 리포트 독/알림 버튼, 오늘의 학습기록(데일리 로그) 등 관련 코드·CSS·디스패처를 전부 삭제. **단 `archiveLog`/`logArchiveEvent`는 남김** — 도시 성장, 망각의 시민 생성, 완료 되돌리기가 이 원자료를 쓴다. `computeCalibration()`도 남김(완료 피드백 넛지 + 망각의 시민 프롬프트). 도시의 "졸업 앨범"(`state.cityView==='archive'`, `renderGraduationArchive`)은 이름만 비슷한 별개 기능이라 그대로 있음.
- **스톱워치/뽀모도로 (2026-10)**: 오늘의 명언 카드로 교체(위 "홈" 참고). `swMode`/`pomo`/`sw.target` 드래그 연결 전부 삭제.

- **선생님(Teacher) 탭 UI 전체**: `renderTeachersPage`, `renderTeacherDetail`, `teacherItemHtml`, 메모/정보 textarea, "꿀팁" 코너, 선생님 상세 화면의 OT-노트 AI 분류기(`otParse`), 선생님별 완료 항목 모달. **단, 데이터 모델(`state.data.teachers[key]`, `TEACHER_LIST`, `getTD()`, `CATS`)과 Classroom 동기화, 할 일 탭의 자동 분류기는 전부 그대로 유지** — 이 데이터를 여전히 자동으로 읽고 쓰기 때문에 마이그레이션이 필요 없었음. 홈 화면 박스, 도시 시각화, 아카이브 통계는 모두 이 데이터를 그대로 읽음.
- **설정의 "보고서 템플릿" 기능**: `TEMPLATES_KEY`, `DEFAULT_TEMPLATES`, 관련 CSS/디스패처 전부 삭제. (이후 생긴 "주간 리포트"와는 별개 기능 — 그것도 2026-10에 제거됨.)
- **BETA 뱃지**: 도시 탭이 처음 나왔을 때 붙였던 `beta:true`/`.beta-pill` 전부 제거.
- **테두리 스타일 UI**: `.city-graduating`처럼 색 테두리+틴트 배경으로 되어있던 요소를 앱 표준 글래스(`var(--glass)` + `backdrop-filter:blur(var(--blur))` + `var(--border)`)로 통일. "글씨 겉에 테두리 두르는 게 AI스럽다"는 사용자 피드백 반영 — 앞으로 새 UI를 추가할 때도 이 원칙 유지할 것(강조는 글래스 배경 차이/색상으로, 딱딱한 컬러 테두리로 하지 말 것).
- **네이티브 `<select>` 팝업이 흰 배경으로 뜨던 버그**: `.add-input`류로 닫힌 `<select>` 자체는 다크로 스타일링돼 있었지만, 그걸 눌러서 펼쳐지는 옵션 목록은 브라우저/OS가 직접 그리는 부분이라 일반 CSS로는 손이 안 닿아서 항상 흰 배경으로 떴다(실사용 스크린샷으로 발견). `:root`에 `color-scheme: dark;` 한 줄 추가로 해결 — 이 선언이 있으면 select 팝업·날짜 picker·스크롤바 같은 브라우저 기본 UI 전체가 다크로 그려짐. 이 앱은 라이트 모드가 아예 없으니 새로 추가하는 네이티브 폼 컨트롤도 이 선언 덕에 자동으로 맞춰짐 — 개별 컴포넌트마다 따로 손볼 필요 없음.

## 망각의 시민 · 완료 피드백 · 간격 반복 · 캘리브레이션 (2026-11 전부 제거)

사용자 요청("망각의 시민도 없애")으로 복습 생성(`generateRecall`, Anthropic API 직접 호출), 과목별 시민·말풍선, SM-2 스케줄러, 완료 후기 대화창, 캘리브레이션, 설정의 Claude API 키 칸, 알림의 "마지막 완료 취소"를 모두 삭제했다. `state.data.recall`/`recallRequests`/`recallReserve` 데이터는 로드·저장 시 그대로 보존만 한다(화면에선 안 쓰임). 이제 앱은 Anthropic API를 전혀 부르지 않는다.

## 아카이브 로그 (append-only 원자료)

아카이브 *탭*과 주간 리포트는 2026-10에 제거됐지만 원자료는 남아 있다. **핵심 원칙**: `state.data.archiveLog`를 절대 편집하지 않고, 요약은 매번 여기서 다시 계산.

- `logArchiveEvent(entry)`: `toggleAssignment`에서 과제를 완료할 때 `{id, ts, createdAt, subject, subjectKey, kind:'assignment', text}`로 남긴다(완료 취소하면 그 줄을 지움). 예전 수업 과제/자율학습/복습 기록도 그대로 남아 있다.
- 쓰는 곳: `cityGrowth()`(도시 성장 — 나무 밀도).

## 알림 (Notification Bell)

우상단 버튼이 설정에서 알림 벨로 바뀜(`renderTopbarMini`, `computeNotifications()`).

- **의도적으로 좁은 범위**: 디데이가 정확히 D-7일 때만, 과제 마감이 정확히 3일 전/1일 전일 때만 알림. 그 외엔 조용함(사용자 요구사항 원문: "그 외엔 조용히 아무것도 안 뜸").
- `renderNotificationsModal()`: 알림 목록.
- `.notif-badge`로 벨 위에 알림 개수 표시.

## 도시(City) — 3D 시각화

`CITY3D` 네임스페이스에 vendored three.js(OrbitControls 포함) + 커스텀 GLB 에셋(Kenney 에셋 병합)으로 만든 3D 씬. **미완료 과제 하나 = 집 한 채**(`collectCityCitizens` → `asgCityEntry`, 색은 `subjectOfTag`로 찾은 과목 색). 마감이 지난 과제만 흐려진다(`asgDecayStage`: D+1~2 → 1, D+3~6 → 2, 그 이상 → 3). 집을 누르면 옆 패널에서 바로 완료 처리. 완료한 과제는 그 주가 끝날 때까지 "졸업 예정"으로 남았다가 졸업 앨범(`renderGraduationArchive`)으로 넘어감(예전 수업 과제/자율학습 완료 기록도 앨범엔 그대로 남음). 차(수업 과제)는 더 이상 만들지 않는다. **도시 크기는 과제 수에 맞춰 커진다**(`isoGridDim`): 1채 → 1칸, ≤4 → 2×2, ≤9 → 3×3(+십자 도로), ≤16 → 4×4 … 끝없이(N은 1,2,4,5,7,8…, 3의 배수는 건너뜀). **바깥을 두르는 순환 도로**(`roadIdxs = [-1, …안쪽, N]`)가 항상 있어서 집이 1채여도 도로·차가 있다. 카메라는 최소 8칸 크기 기준 거리(`viewSpan`)에서 보므로 작은 마을은 화면 가운데 작게, 주변은 어둡게 비어 보인다. **자동차·행인은 병풍**: 도로 수에 비례해 차(최대 40)가 달리고 인도엔 행인(최대 24)이 걷고, 빈 구획엔 주민이 어슬렁거린다. 셋 다 누를 수 없다.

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
