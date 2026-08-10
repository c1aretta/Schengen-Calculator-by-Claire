# 쉥겐 90/180 계산기 (Supabase 버전)

Claude Artifact 버전과 기능은 동일하지만, 저장소가 Claude의 `window.storage` 대신
**Supabase**를 씁니다. 그래서 이 버전은:

- Claude 계정, 로그인, 플랜(Free/Pro)과 **완전히 무관**하게 작동해요.
- 첫 방문 시 브라우저에 코드가 **자동으로 배정**돼서, 아무것도 안 해도 자동 저장돼요.
- "가족·지인에게 공유하기" 링크는 **스냅샷이 아니라 실시간**이에요 — 기록이 바뀌어도
  링크를 다시 만들 필요가 없어요.

---

## 1. Supabase 프로젝트 준비

이미 Supabase 프로젝트가 있으시니, 아래 SQL만 실행하면 돼요.

Supabase 대시보드 → 해당 프로젝트 → **SQL Editor** → 아래 전체를 붙여넣고 실행:

```sql
create table if not exists schengen_records (
  code text primary key,
  stays jsonb not null default '[]'::jsonb,
  planned_trips jsonb not null default '[]'::jsonb,
  label text not null default '',
  updated_at timestamptz not null default now()
);

alter table schengen_records enable row level security;

-- 코드를 아는 사람은 누구나 읽고 쓸 수 있음 (코드 자체가 접근 제어 역할)
-- 이건 지금 Claude 버전의 "동기화 코드"와 동일한 보안 모델이에요.
create policy "public read" on schengen_records
  for select using (true);

create policy "public upsert" on schengen_records
  for insert with check (true);

create policy "public update" on schengen_records
  for update using (true);
```

### API 키 확인

Supabase 대시보드 → **Project Settings → API**에서 아래 두 값을 복사해두세요:

- **Project URL** (예: `https://xxxxxxxx.supabase.co`)
- **anon public** key (긴 문자열)

> ⚠️ `service_role` 키가 아니라 **`anon` `public`** 키를 써야 해요. `service_role` 키는
> 절대 클라이언트(브라우저) 코드에 넣으면 안 돼요 — 이건 위의 RLS 정책과 무관하게
> 모든 권한을 가진 키라서, 코드에 노출되면 누구나 테이블 전체를 조작할 수 있어요.

---

## 2. 코드에 값 채워넣기

`index.html` 안에서 아래 부분을 찾아서 (Ctrl+F로 `YOUR_SUPABASE_URL` 검색):

```js
var SUPABASE_URL = 'YOUR_SUPABASE_URL';
var SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
```

방금 복사한 값으로 바꿔주세요:

```js
var SUPABASE_URL = 'https://xxxxxxxx.supabase.co';
var SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...';
```

이 두 줄만 바꾸면 나머지 코드는 손댈 필요 없어요.

---

## 3. GitHub에 올리기

```bash
git init
git add .
git commit -m "쉥겐 계산기 - Supabase 버전"
git branch -M main
git remote add origin https://github.com/내계정/schengen-calculator.git
git push -u origin main
```

(이미 만들어둔 저장소가 있다면 그걸 remote로 쓰시면 돼요.)

---

## 4. Vercel에 배포하기

1. [vercel.com](https://vercel.com) → **Add New → Project**
2. 방금 올린 GitHub 저장소 선택
3. Framework Preset: **Other** (별도 빌드 과정이 없는 순수 정적 HTML이라 그대로 두면 돼요)
4. Build Command / Output Directory: 비워둬도 됨 (정적 파일 하나뿐이라 빌드 불필요)
5. **Deploy** 클릭

배포가 끝나면 `https://내프로젝트.vercel.app` 같은 진짜 공개 주소가 생겨요. 이 주소는
Claude 아티팩트 때와 달리 **완전한 실제 웹페이지**라서, 이후 "공유 링크 만들기"를 누르면
`https://내프로젝트.vercel.app/?view=ABC123` 같은 링크가 자동으로 정확하게 만들어져요
(예전처럼 주소를 따로 붙여넣을 필요 없어요).

---

## 이 버전에서 달라진 점 (Claude 버전 대비)

| 항목 | Claude 버전 | Supabase 버전 |
|---|---|---|
| 저장 조건 | 로그인 + Pro 이상 플랜 필요 | 없음 (누구나) |
| 자동 배정 코드 | 없음 (수동 생성) | 첫 방문 시 자동 생성·저장 |
| 공유 링크 | 스냅샷 (매번 새로 만들어야 함) | 실시간 (다시 만들 필요 없음) |
| Publish 주소 | 직접 붙여넣어야 함 | 자동 (진짜 페이지라 문제 없음) |
| 여러 일정 겹침 감지, 90/180일 계산 로직, 다국어 등 | 동일 | 동일 (코드 그대로 재사용) |

## 보안 관련 참고

지금 설정한 RLS 정책은 "코드를 아는 사람은 읽기·쓰기 다 가능"이에요. Claude 버전의
동기화 코드와 정확히 같은 신뢰 모델이라, 코드는 가족 안에서만 공유하세요. 더 강한 보안이
필요해지면(예: 실제 로그인 붙이기) Supabase Auth를 추가로 연동할 수 있어요 — 그때 다시
말씀해주시면 도와드릴게요.
