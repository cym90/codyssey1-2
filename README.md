# 책장 - 독서 기록 SPA

React 18과 Supabase를 연동해 읽은 책의 제목, 저자, 별점, 메모를 기록하고 관리하는 단일 페이지 애플리케이션(SPA)입니다.  
별도의 빌드 도구 없이 단일 `index.html` 구조로 구성되어 있으며, 브라우저에서 Supabase Project URL과 Publishable key(또는 anon 키)를 직접 입력·검증해 연결할 수 있습니다.

- **배포 URL:file:///E:/%EA%B2%BD%EB%82%A8CODYSSEY/1-2(%EC%A0%9C%EC%B6%9C%EC%9A%A9)/index%20(3).html
- **GitHub Repository:** [https://github.com/your-username/your-repo-name`](https://github.com/cym90/codyssey1-2/blob/main/index%20%EC%B1%85%EC%9E%A5.html)

---

## 1. 기술 스택

- **Frontend:** React 18 (`react@18.3.1`, `react-dom@18.3.1`), Babel Standalone (`@babel/standalone@7.25.6`)
- **Routing:** Hash 기반 커스텀 SPA 라우터 (`useHashRoute`)
- **Backend / Database:** Supabase (`@supabase/supabase-js@2.118.0`)
- **Styling:** 순수 CSS (CSS Custom Properties 기반 디자인 토큰)

---

## 2. 라우트 및 화면 구성

| 경로 | 페이지 | 주요 기능 |
| --- | --- | --- |
| `#/` | `HomePage` | 서비스 소개, 최근 추가한 책 3권 미리보기, Supabase 연결 설정 패널 |
| `#/books` | `BookListPage` | 전체 도서 목록 조회, 제목/저자 실시간 검색, 최소 별점 필터링 |
| `#/books/new` | `BookFormPage` | 새 책 등록 폼 (필수값 검증, 메모 200자 제한, 실시간 책 카드 미리보기) |
| `#/books/:id` | `BookDetailPage` | 선택한 책 상세 조회, 수정 이동, 2단계 삭제 확인(`삭제` → `정말 삭제`) |
| `#/books/:id/edit` | `BookFormPage` | 기존 책 정보 불러오기 및 수정 저장 |
| 그 외 경로 | `NotFoundPage` | 잘못된 경로 접근 시 안내 메시지 및 홈 이동 버튼 제공 |

---

## 3. 코드 구조 (단일 파일 내 모듈 분리)

`index.html` 내부 스크립트는 역할별로 명확히 구분되어 있습니다.

- **`lib/supabaseClient` 영역:** `localStorage` 기반 설정 로드(`sb_cfg`), `supabase.createClient` 초기화, `books` 테이블 CRUD(`create`, `update`, `remove`)
- **`hooks` 영역:** 해시 라우팅(`useHashRoute`), 도서 목록 비동기 조회(`useBooks`), 단건 상세 조회(`useBook`)
- **`components` 영역:** `Button`, `Field`, `Stars`, `Loading`, `ErrorState`, `EmptyState`, `BookCard`, `BookList`, `Layout`, `BookForm`, `SupabaseSetup`
- **`pages` & `App` 영역:** `HomePage`, `BookListPage`, `BookDetailPage`, `BookFormPage`, `NotFoundPage`, 전역 토스트 알림(`ToastCtx`)

---

## 4. Supabase 데이터베이스 설정

Supabase 프로젝트의 **SQL Editor**에서 아래 SQL을 실행하여 `books` 테이블과 접근 정책을 생성합니다.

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

---

## 5. 로컬 실행 방법

정적 HTML 파일이므로 별도 패키지 빌드 없이 로컬 웹 서버로 실행할 수 있습니다.

```bash
# 1) 저장소 클론
git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
cd your-repo-name

# 2) 로컬 정적 서버 실행 (택 1)
npx serve .
# 또는 Python 내장 서버
python -m http.server 3000
```

1. 브라우저에서 `http://localhost:3000`에 접속합니다.
2. 홈 화면 하단의 **Supabase 설정** 패널에 **Project URL**(`https://xxxx.supabase.co`)과 **Publishable key**(`sb_publishable_...` 또는 `anon` 키)를 입력합니다.
3. **연결 확인 후 저장**을 누르면 `books` 테이블 조회 테스트 후 브라우저(`localStorage`)에 저장되고 화면이 새로고침됩니다.

---

## 6. 배포 방법 (Vercel / Netlify)

1. 이 저장소를 GitHub에 푸시합니다. (코드 내에 민감한 API 키가 하드코딩되어 있지 않은지 확인합니다.)
2. Vercel 또는 Netlify에서 해당 GitHub 저장소를 가져옵니다.
3. 별도 빌드 명령어 없이 정적 사이트로 배포합니다.
4. 배포된 URL에 접속해 홈 화면 하단 **Supabase 설정**에서 프로젝트 URL과 Publishable key를 연결하면 모든 CRUD 기능이 동작합니다.

---

## 7. 핵심 구현 포인트

- **일관된 비동기 UI 상태 처리:** 모든 조회 화면에서 `loading`, `error`, `data` 상태를 분리하여 `Loading` 스피너, `ErrorState`(다시 시도 버튼 포함), `EmptyState` 컴포넌트로 통일했습니다.
- **Controlled Form 및 실시간 피드백:** 입력값 변경 시 하단 `BookCard` 미리보기가 즉시 갱신되며, 제목 미입력·별점 범위 이탈·메모 200자 초과 시 필드별 오류 메시지를 표시합니다.
- **상태 변화와 렌더링 연결:** 검색어 및 별점 필터 변경(`useMemo`), 폼 입력값 변경, 저장/삭제 완료 후 전역 토스트 알림(`ToastCtx`) 및 해시 라우트 이동이 유기적으로 연결됩니다.
````[cite: 36]
