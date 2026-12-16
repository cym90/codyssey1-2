# 📚 책장 — 독서 기록 SPA

읽은 책의 **제목 · 저자 · 별점 · 짧은 메모**를 기록하고, 목록에서 검색·필터링하고, 수정·삭제할 수 있는 React SPA입니다.
백엔드는 **Supabase**(원격 DB)를 사용하며, 이 프로젝트의 핵심은 UI보다 **React의 컴포넌트 구조와 데이터 흐름(props / state / 이벤트 / 렌더링)** 입니다.

- 🔗 배포 URL: (https://github.com/cym90/codyssey1-2/tree/main)
- 🔗 GitHub: (https://github.com/cym90/codyssey1-2)

---

## 1. 기술 스택

| 구분 | 사용 기술 |
|---|---|
| UI | React 18.3.1 (UMD, 함수형 컴포넌트 + Hooks) |
| 빌드 | 없음 — 브라우저에서 `@babel/standalone`으로 JSX 변환 |
| 라우팅 | 직접 만든 해시 라우터 (`useHashRoute`, `location.hash`) |
| 백엔드 | Supabase (PostgreSQL + `@supabase/supabase-js` 2.x) |
| 스타일 | 순수 CSS (CSS 변수 사용) |
| 폰트 | Gowun Batang, Noto Sans KR (Google Fonts) |

## 2. 주요 기능

- 책 **목록 조회** (최신순) / **상세 조회** (라우트 파라미터 `:id`)
- 책 **등록 · 수정 · 삭제** (삭제는 2단계 확인)
- 목록 **검색**(제목/저자) + **별점 필터**
- 폼 **유효성 검증**, 필드별 에러 메시지, **제출 중 상태**, 요청 실패 메시지
- **로딩 / 에러(다시 시도) / 빈 상태**를 공통 컴포넌트로 통일
- 저장·삭제 성공 시 **토스트 알림**
- 잘못된 주소 접근 시 **Not Found** 화면

## 3. 라우트

| 경로 | 페이지 | 설명 |
|---|---|---|
| `/` | `HomePage` | 소개 + 최근 추가한 책 3권 + Supabase 설정 |
| `/books` | `BookListPage` | 전체 목록, 검색, 별점 필터 |
| `/books/new` | `BookFormPage` | 책 등록 |
| `/books/:id` | `BookDetailPage` | 상세, 수정/삭제 |
| `/books/:id/edit` | `BookFormPage` | 책 수정 |
| 그 외 | `NotFoundPage` | 잘못된 주소 |

> 해시 방식이므로 실제 주소는 `https://.../#/books/123` 형태입니다.

## 4. 실행 방법

### 4-1. Supabase 준비
1. [Supabase](https://supabase.com)에서 프로젝트를 만듭니다.
2. **SQL Editor**에서 아래 SQL을 실행합니다.

```sql
create table books (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  author text,
  rating int,
  memo text,
  created_at timestamptz default now()
);
alter table books enable row level security;
create policy "public all" on books
  for all using (true) with check (true);
grant select, insert, update, delete on public.books to anon, authenticated;
notify pgrst, 'reload schema';
```

3. **Project URL**과 **Publishable key**(`sb_publishable_...`, 예전 이름 anon key)를 복사해 둡니다.

### 4-2. 로컬 실행
빌드 도구가 필요 없습니다. 파일을 내려받아 간단한 서버로 열면 됩니다.

```bash
git clone <레포지토리 URL>
cd <레포 폴더>
python3 -m http.server 5173
# 브라우저에서 http://localhost:5173 접속
```

1. 홈 화면 아래 **Supabase 설정** 패널에 URL과 Publishable key를 입력합니다.
2. **연결 확인 후 저장**을 누르면 `books` 테이블 접근을 확인한 뒤 값이 **이 브라우저의 localStorage**에 저장됩니다.

### 4-3. 배포 (Vercel / Netlify / GitHub Pages)
정적 파일 1개이므로 `index.html`로 올리면 됩니다.

> ⚠️ **배포 전 필수:** localStorage 설정은 **브라우저마다 따로** 저장되므로, 배포한 사이트에 처음 접속한 사람은 "Supabase 설정이 필요합니다"를 보게 됩니다.
> 코드 상단의 상수에 값을 직접 넣고 배포하세요.
>
> ```js
> const SUPABASE_URL = saved.url || 'https://xxxx.supabase.co';
> const SUPABASE_ANON_KEY = saved.key || 'sb_publishable_...';
> ```
>
> - 여기에는 **Publishable(anon) key만** 넣습니다. `service_role` / secret key는 절대 넣지 않습니다.
> - 위 SQL의 `public all` 정책은 학습용이라 누구나 읽고 쓸 수 있습니다.

## 5. 파일 구조

앱 전체가 `index.html` 한 파일 안에 있고, 주석 구분선으로 역할을 나눴습니다.

```
.
├── index.html     # 전체 앱 (책장.html)
└── README.md
```

| 구간 (`index.html` 내부) | 역할 | 포함된 것 |
|---|---|---|
| `lib/supabaseClient` | DB 연결·API | `db`, `api.create / update / remove` |
| `hooks` | 데이터·라우팅 로직 | `useHashRoute`, `useBooks`, `useBook` |
| `components` | 재사용 UI | `Button`, `Field`, `Stars`, `Loading`, `ErrorState`, `EmptyState`, `BookCard`, `BookList`, `Layout`, `BookForm`, `SupabaseSetup` |
| `pages` | 라우트 단위 화면 | `HomePage`, `BookListPage`, `BookDetailPage`, `BookFormPage`, `NotFoundPage` |
| `App (routing)` | 라우팅 + 전역 알림 | `App` |

---

코드 구조

한 파일 안에서 주석으로 층을 나누었습니다.

lib/supabaseClient  → db, api                      서버와 통신
hooks               → useHashRoute, useBooks, useBook   데이터·라우팅 로직
components          → Button, Field, Stars, Loading, ErrorState, EmptyState,
                      BookCard, BookList, Layout, BookForm, SupabaseSetup
pages               → HomePage, BookListPage, BookDetailPage,
                      BookFormPage, NotFoundPage
                      
App                 → 주소에 맞는 페이지 선택
컴포넌트 트리
App  (ToastCtx.Provider)
└── Layout  (공통 헤더 + 내비게이션)
    ├── HomePage
    │   ├── BookList → BookCard → Stars
    │   ├── Loading / ErrorState / EmptyState
    │   └── SupabaseSetup → Field, Button
    ├── BookListPage
    │   └── BookList → BookCard → Stars
    ├── BookDetailPage → Stars, Button
    ├── BookFormPage
    │   └── BookForm → Field, BookCard(미리보기), Button
    └── NotFoundPage → EmptyState
    
컴포넌트를 나눈 기준
왜 컴포넌트로 나누나
재사용: 한 번 만든 조각을 여러 곳에서 쓰고, 고칠 때는 한 곳만 바꿉니다.
관심사 분리: 데이터 가져오기, 화면 그리기, 페이지 고르기가 섞이지 않습니다.
상태 범위 제한: 상태를 필요한 곳에만 두어 다른 곳에 영향을 주지 않습니다.
가독성: <BookList books={shown} /> 한 줄로 의도가 드러납니다.

1. 두 번 이상 반복되는 UI는 뺀다
BookCard: 홈, 목록, 폼 미리보기에서 함께 씁니다. 그래서 미리보기가 실제 카드와 항상 같습니다.
Stars: 카드와 상세 페이지에서 별점을 그립니다.
Button: loading일 때 "처리 중..."을 보여주고 비활성화하는 동작을 한곳에 모았습니다.

3. 반복되는 화면 상태 패턴도 컴포넌트로

데이터를 불러오는 모든 페이지는 로딩, 에러, 빈 목록, 정상의 네 경우를 처리합니다. Loading, ErrorState, EmptyState 덕분에 페이지에서는 분기만 쓰면 됩니다.

jsx
loading ? <Loading /> : error ? <ErrorState .../> : books.length === 0 ? <EmptyState .../> : <BookList .../>

3. 데이터 로직(hooks)과 화면(components)을 분리

useBooks, useBook은 Supabase 호출과 로딩·에러 상태만 다루고 화면을 모릅니다. BookCard는 데이터가 어디서 왔는지 모릅니다. 백엔드를 바꿔도 화면 컴포넌트는 손대지 않아도 됩니다.

4. 라우트 하나 = 페이지 컴포넌트 하나

App은 주소를 보고 페이지를 고르기만 하고, 공통 헤더는 Layout이 감쌉니다.

5. "무엇을 할지"는 props로 받는다
BookCard는 onClick만 받고, 어디로 갈지는 BookList가 정합니다. 미리보기에서는 빈 함수를 넘겨 클릭해도 아무 일이 없게 합니다.
BookForm은 initial, submitLabel, onSubmit을 받아 추가와 수정이 같은 폼을 공유합니다. 둘의 차이(insert/update, 초기값)는 BookFormPage가 처리합니다.

6. 상태는 쓰는 곳에 둔다
상태	위치
입력값, 검증 에러, 제출 중 여부	BookForm
검색어, 최소 별점	BookListPage
삭제 확인 여부	BookDetailPage
토스트 알림	ToastCtx (Context, 여러 페이지 공용)

7. 독립된 기능은 통째로 하나에

SupabaseSetup은 입력, 연결 테스트, 저장, 안내 SQL까지 자체 상태를 가진 하나의 기능이라 <SupabaseSetup /> 한 줄로 붙이고 뗄 수 있습니다.

요약: 반복되면 뺀다 · 역할이 다르면 나눈다 · 상태는 쓰는 곳에 둔다

개선할 점
[ ] Field의 <label>을 htmlFor/id로 입력창과 연결 (접근성)
[ ] 실제 프로젝트 구조로 파일 분리 (lib/, hooks/, components/, pages/) + Vite 빌드
[ ] Supabase Auth로 로그인하고 사용자별 RLS 정책 적용
[ ] 브라우저 Babel 변환 대신 사전 빌드로 초기 로딩 속도 개선

---
## 6. props와 state — 상태를 어디에 두었는가

### 6-1. props와 state의 차이 (이 프로젝트 기준)

| | props | state |
|---|---|---|
| 정의 | 부모가 자식에게 **내려주는** 값 | 컴포넌트가 **스스로 가진** 값 |
| 변경 | 자식이 직접 바꿀 수 없음 (읽기 전용) | `setXxx`로만 변경 → 리렌더링 |
| 예시 | `BookCard`의 `book`, `onClick` | `BookListPage`의 `q`, `min` |

### 6-2. state가 있는 위치

| 컴포넌트 | state | 이 위치에 둔 이유 |
|---|---|---|
| `App` | `path` (`useHashRoute` 훅), `toast` | 화면 전환과 알림은 앱 전체에 영향 → 최상단 |
| `HomePage`, `BookListPage` | `books`, `loading`, `error` (`useBooks` 훅) | 이 페이지들만 목록이 필요 |
| `BookDetailPage`, `BookFormPage` | `book`, `loading`, `error` (`useBook` 훅) | 이 페이지들만 책 1권이 필요 |
| `BookListPage` | `q`, `min` | 입력창·셀렉트·목록의 **공통 부모**가 가져야 같이 반응 |
| `BookDetailPage` | `ask`, `busy`, `fail` | 삭제 확인/진행/실패는 이 화면에서만 쓰는 UI 상태 |
| `BookForm` | `v`, `errors`, `submitting`, `fail` | 입력 필드와 **미리보기**가 같은 `v`를 봐야 함 |
| `SupabaseSetup` | `url`, `key`, `status`, `busy` | 설정 패널 내부에서만 쓰임 |

> `BookListPage`의 `shown`(필터 결과)은 state가 아니라 `useMemo`로 `books`, `q`, `min`에서 **계산한 파생값**입니다. 중복 state를 만들지 않아 값이 어긋날 일이 없습니다.

### 6-3. 하향 흐름 — props (부모 → 자식)

```mermaid
flowchart TD
  App["App<br/>state: path, toast"]
  App -->|"path, children(page)"| Layout
  App -->|"id"| BookDetailPage
  App -->|"id"| BookFormPage

  BookListPage["BookListPage<br/>state: q, min, books"] -->|"books(shown)"| BookList
  HomePage["HomePage<br/>state: books"] -->|"books(3권)"| BookList
  BookList -->|"book, onClick"| BookCard
  BookCard -->|"value"| Stars

  BookFormPage["BookFormPage<br/>state: book"] -->|"initial, submitLabel, onSubmit"| BookForm
  BookForm["BookForm<br/>state: v, errors, ..."] -->|"label, error, children"| Field
  BookForm -->|"book = v (미리보기)"| BookCard
  BookForm -->|"variant, loading"| Button
```

| 부모 → 자식 | 내려주는 props | 의미 |
|---|---|---|
| `App` → `Layout` | `path`, `children` | 현재 메뉴 강조, 선택된 페이지 렌더링 |
| `App` → 상세/폼 페이지 | `id` | URL에서 뽑은 책 id (`key={id}`로 id가 바뀌면 컴포넌트를 새로 생성) |
| 목록 페이지 → `BookList` → `BookCard` | `books` → `book`, `onClick` | 데이터 + 클릭 시 동작 |
| `BookFormPage` → `BookForm` | `initial`, `submitLabel`, `onSubmit` | 초기값, 버튼 문구, 저장 동작 |
| 페이지 → `ErrorState` / `EmptyState` | `message`, `onRetry` / `message`, `action` | 에러·빈 상태 문구와 버튼 |
| 여러 곳 → `Button` | `variant`, `loading`, `onClick` … | 모양/진행 중 상태 변경 (나머지는 `...p`로 전달) |

### 6-4. 상향 흐름 — 자식이 부모에게 알리는 방법

React의 데이터는 아래로만 흐르므로, 자식이 위로 알릴 때는 **부모가 내려준 함수를 호출**합니다.

| 방식 | 예시 | 흐름 |
|---|---|---|
| **콜백 props** | `BookCard`의 `onClick` | 카드 클릭 → `BookList`가 만든 `() => go('/books/' + b.id)` 실행 → 주소 변경 |
| **콜백 props** | `ErrorState`의 `onRetry` | "다시 시도" 클릭 → 부모 훅의 `reload()` → 데이터 재요청 |
| **콜백 props** | `BookForm`의 `onSubmit(data)` | 폼 검증 통과 → **결과 데이터만** `BookFormPage.save`로 전달 |
| **예외 전달** | `save` 안의 `throw error` | 저장 실패 → `BookForm`의 `try/catch`가 받아 `fail` 메시지 표시 |
| **Context** | `ToastCtx`의 `notify` | 페이지 → (props 없이) `App`의 `setToast` 호출 → 토스트 표시 |
| **URL(hash)** | `go(path)` | `location.hash` 변경 → `hashchange` → `App`의 `setPath` → 화면 전환 |

**예: "책 등록" 한 번의 흐름**

```mermaid
sequenceDiagram
  actor U as 사용자
  participant F as BookForm
  participant P as BookFormPage
  participant S as Supabase
  participant A as App

  U->>F: 입력 (onChange → setV)
  F-->>U: 미리보기(BookCard) 즉시 갱신
  U->>F: 등록 버튼 (submit)
  F->>F: validate() → errors, submitting=true
  F->>P: onSubmit(data) ⬆
  P->>S: api.create(data)
  S-->>P: row (또는 error → throw)
  P->>A: notify('등록했어요.') ⬆ (Context)
  A->>A: setToast → 토스트 렌더링
  P->>A: go('/books/' + row.id) → hash 변경 ⬆
  A->>A: setPath → BookDetailPage 렌더링
```

### 6-5. 상태 끌어올리기(Lifting State Up) — 올린 것 / 올리지 않은 것

**올린 것**
- `q`, `min` → `BookListPage`: 검색창·별점 셀렉트·목록 모두가 같은 값을 봐야 하므로 **가장 가까운 공통 부모**에 둡니다.
- `v` → `BookForm`: 입력 필드와 미리보기가 같은 값을 공유합니다.
- `toast` → `App`: 어느 페이지에서든 알림을 띄워야 하므로 최상단에 두고 Context로 호출합니다.
- `path` → `App`: 화면 전환을 결정하는 값입니다.

**일부러 올리지 않은 것: `books`**
- `HomePage`와 `BookListPage`가 각자 `useBooks()`를 호출합니다. **훅의 state는 컴포넌트 인스턴스마다 따로 생기므로** 두 페이지가 같은 데이터를 공유하지 않습니다.
- 등록·수정·삭제 후 `go()`로 이동하면 다음 페이지가 **새로 마운트되면서 다시 조회**합니다. 그래서 목록을 직접 갱신하는 코드가 필요 없고 항상 최신 데이터가 보입니다.
- 대신 페이지마다 같은 데이터를 다시 요청합니다. 규모가 커지면 Context나 캐시 라이브러리로 올리는 것을 고려할 수 있습니다.

**`initial`(props)을 `useState`로 복사하는 부분**
- `BookForm`은 `useState(initial)`로 값을 **처음 한 번만** 복사합니다. 이후 `initial`이 바뀌어도 자동 반영되지 않습니다.
- 그래서 `BookFormPage`가 `book` 로딩이 끝난 **뒤에만** `BookForm`을 렌더링하고, `App`이 `key={id}`로 id마다 컴포넌트를 새로 만듭니다.

### 6-6. 이벤트 → 상태 변경 → 렌더링 변화

| 사용자 이벤트 | 바뀌는 state | 렌더링 변화 |
|---|---|---|
| 검색어 입력 / 별점 선택 | `q` / `min` | 목록이 즉시 필터링, 결과 없으면 "조건에 맞는 책이 없습니다." |
| 폼 입력 | `v` | 아래 **미리보기 카드**와 메모 글자 수(`n/200`) 갱신 |
| 제출 클릭 | `errors`, `submitting` | 필드별 에러 표시 / 버튼이 "처리 중..."으로 비활성화 |
| 저장·삭제 성공 | `toast` | 화면 하단 토스트 표시 후 2.5초 뒤 사라짐 |
| 삭제 클릭 | `ask` | "정말 삭제 / 취소" 버튼으로 전환 |
| 페이지 진입 / 다시 시도 | `loading`, `error`, `books` | 스피너 → 목록 / 에러 + 다시 시도 / 빈 상태 |
| 메뉴 클릭 | URL hash → `path` | 해당 페이지로 교체, 메뉴 강조 변경 |

### 6-7. 로딩 / 에러 / 빈 상태 처리

모든 데이터 화면이 같은 순서로 분기하고, 같은 컴포넌트를 재사용합니다.

```jsx
{loading ? <Loading />
  : error ? <ErrorState message={error} onRetry={reload} />
  : books.length === 0 ? <EmptyState message="표시할 데이터가 없습니다." action={...} />
  : <BookList books={books} />}
```

| 상태 | 컴포넌트 | 문구 |
|---|---|---|
| 로딩 | `Loading` | 불러오는 중... (스피너) |
| 에러 | `ErrorState` | 요청에 실패했습니다. 다시 시도하세요. + 원인 + 다시 시도 버튼 |
| 빈 상태 | `EmptyState` | 표시할 데이터가 없습니다. / 조건에 맞는 책이 없습니다. |

## 7. useEffect — 언제 실행되고, 무엇에 의존하며, 데이터 요청과 어떤 관계인가

### 7-1. 언제 실행되는가

- 컴포넌트 함수는 **렌더링 중에 JSX를 계산하는 일만** 합니다. 서버 요청처럼 화면 밖의 일(부수 효과)은 렌더링이 끝나 **화면에 반영된 뒤** `useEffect`에서 실행합니다.
- 실행 시점은 의존성 배열이 결정합니다.

| 의존성 배열 | 실행 시점 | 이 프로젝트에서 |
|---|---|---|
| 생략 | 매 렌더링 후 | 사용하지 않음 (무한 루프 위험) |
| `[]` | 마운트 후 **1회** | `useHashRoute` |
| `[a, b]` | 마운트 후 1회 + `a` 또는 `b`가 **바뀔 때마다** | `useBooks`, `useBook` |

- effect가 함수를 반환하면 그것이 **cleanup**입니다. 다음 effect 실행 직전, 그리고 언마운트될 때 실행됩니다.
- 이 앱은 `React.StrictMode`를 쓰지 않고 production 빌드를 사용하므로, 개발 모드의 effect 이중 실행은 일어나지 않습니다.

### 7-2. 프로젝트의 useEffect 3개

| 위치 | 코드 | 의존성 | 실행 시점 | 하는 일 |
|---|---|---|---|---|
| `useHashRoute` | `addEventListener('hashchange', f)` | `[]` | 앱 마운트 시 1회 | 주소(hash)가 바뀔 때마다 `setPath` 호출. cleanup에서 `removeEventListener`로 리스너 해제 |
| `useBooks` | `load()` | `[load]` | `HomePage` / `BookListPage` 마운트 시 | 책 **목록** 조회 |
| `useBook(id)` | `load()` | `[load]` → `load`는 `[id]`에 의존 | `BookDetailPage` / `BookFormPage` 마운트 시, `id`가 바뀔 때 | 책 **1권** 조회 |

### 7-3. 의존성이 연결되는 방식

```jsx
// useBook(id) — id가 바뀌면 load가 새로 만들어지고 → effect가 다시 실행된다
const load = useCallback(async () => {
  setLoading(true); setError(null);
  const { data, error } = await db.from('books').select('*').eq('id', id).maybeSingle();
  if (error) setError(error.message); else setBook(data);
  setLoading(false);
}, [id]);                          // ① id가 바뀔 때만 load 함수가 새로 만들어짐

useEffect(() => { load(); }, [load]);   // ② load가 바뀔 때만 effect 실행
```

- `useBook`은 **`id` → `useCallback` → `load` → `useEffect`** 순서로 의존성이 이어집니다. 즉 `id`가 바뀌면 자동으로 다시 조회합니다.
- `useBooks`의 `load`는 `useCallback(..., [])`이라 함수가 한 번만 만들어지므로, effect도 **마운트 시 1회**만 실행됩니다.
- **왜 `useCallback`으로 감쌌나?** effect의 의존성 배열에 `load`를 넣어야 하는데, 함수는 렌더링마다 새로 만들어집니다. 그대로 두면 `load`가 매번 바뀌어 effect가 매번 실행되고, `load` 안의 `setLoading` 때문에 다시 렌더링되는 **무한 루프**가 됩니다. `useCallback`으로 함수의 정체성을 고정해 이를 막았습니다.
- 같은 `load`를 `reload`로 내보내서, 에러 화면의 **"다시 시도"** 버튼(`onRetry`)이 effect를 거치지 않고 직접 호출합니다.

### 7-4. 데이터 요청과의 관계 — 조회는 effect, 쓰기는 이벤트 핸들러

| 요청 | 어디서 실행하나 | 이유 |
|---|---|---|
| 목록 조회 (`select`) | `useBooks`의 **useEffect** | 사용자의 행동 없이 "화면이 나타났을 때" 자동으로 필요함 |
| 상세 조회 (`select ... eq('id')`) | `useBook`의 **useEffect** | 화면이 나타나거나 `id`가 바뀌었을 때 필요함 |
| 등록 / 수정 (`insert`, `update`) | `BookFormPage.save` — **submit 이벤트 핸들러** | 사용자가 제출을 눌렀을 때만 실행해야 함 |
| 삭제 (`delete`) | `BookDetailPage.del` — **클릭 이벤트 핸들러** | 사용자가 "정말 삭제"를 눌렀을 때만 실행해야 함 |
| 다시 시도 | `ErrorState`의 `onRetry` → `reload()` | 사용자가 버튼을 눌렀을 때 직접 호출 |

> 정리: **"화면이 나타나서 필요한 요청"은 useEffect, "사용자가 시킨 요청"은 이벤트 핸들러**에서 실행합니다.

### 7-5. 조회 흐름 (`/books` 진입 시)

```mermaid
sequenceDiagram
  participant R as React
  participant P as BookListPage
  participant H as useBooks 훅
  participant S as Supabase

  R->>P: ① 첫 렌더 (loading=true, books=[])
  P-->>R: Loading 컴포넌트 반환 → 화면에 스피너 표시
  R->>H: ② 화면 반영 후 useEffect 실행 → load()
  H->>S: ③ select('*') 요청
  S-->>H: ④ data 또는 error
  H->>R: setBooks / setError + setLoading(false)
  R->>P: ⑤ 리렌더 → 목록 / 에러 / 빈 상태 중 하나 표시
```

| 단계 | state | 화면 |
|---|---|---|
| 요청 중 | `loading=true` | `Loading` (스피너) |
| 성공, 데이터 있음 | `books=[...]`, `loading=false` | `BookList` |
| 성공, 데이터 없음 | `books=[]`, `loading=false` | `EmptyState` ("표시할 데이터가 없습니다.") |
| 실패 | `error="..."`, `loading=false` | `ErrorState` + "다시 시도" |

**다른 시나리오**
- **상세 → 다른 책으로 이동**: `id`가 바뀜 → `useCallback([id])`로 `load`가 새로 만들어짐 → effect 재실행 → 재조회. (앱에서는 `key={id}`로 컴포넌트가 새로 만들어지기도 합니다.)
- **저장/삭제 후 목록으로 이동**: `go('/books')` → `BookListPage`가 새로 마운트됨 → effect 실행 → **자동 재조회**. 그래서 목록을 직접 갱신하는 코드가 없어도 항상 최신입니다. (6-5 참고)
- **언마운트**: `useHashRoute`의 cleanup이 `hashchange` 리스너를 해제합니다. 조회 effect에는 정리할 것이 없어 cleanup이 없습니다.

### 7-6. 알아둘 점 (한계와 개선 여지)

- **등록 화면(`/books/new`)에서도 `useBook('')`이 호출됩니다.** Hooks는 조건부로 호출할 수 없어서 훅 자체는 항상 실행하고, 결과는 `id &&` 조건으로 무시합니다. 그 결과 불필요한 조회 요청이 한 번 나갑니다. 개선하려면 `useBook` 안에서 `id`가 없으면 요청 없이 바로 종료하도록 바꾸면 됩니다.
- **요청 취소 처리가 없습니다.** 응답이 오기 전에 다른 `id`로 바뀌면 이전 응답이 늦게 도착할 수 있는데, 현재는 `key={id}`로 컴포넌트를 새로 만들어 문제를 피합니다. 더 안전하게 하려면 cleanup에서 "무시 플래그"나 `AbortController`로 이전 요청을 무효화합니다.
- **페이지가 바뀔 때마다 다시 조회합니다.** 데이터를 공유하는 캐시가 없기 때문입니다. 단순하고 항상 최신이라는 장점이 있고, 요청이 중복된다는 단점이 있습니다.

## 8. 보안 메모

- 클라이언트에는 **Publishable(anon) key만** 사용합니다. secret / `service_role` key는 코드와 레포에 절대 넣지 않습니다.
- 학습용으로 RLS 정책을 전체 허용(`public all`)했습니다. 실제 서비스라면 Auth를 붙이고 사용자별 정책으로 바꿔야 합니다.
