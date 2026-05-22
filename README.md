# 공주대 교육서비스 SERVQUAL 실시간 설문 — 설치·배포 안내

학생들이 휴대폰(QR/링크)으로 응답하면, 교수님 화면(`dashboard.html`)에 **실시간으로** 집계·시각화되는 웹앱입니다. 데이터는 무료 Supabase에 저장됩니다.

구성 파일은 4개입니다.
- `index.html` — 학생 응답 페이지 (QR로 배포할 주소)
- `dashboard.html` — 교수용 실시간 대시보드 (강의 화면에 띄움)
- `config.js` — Supabase 주소·키, 세션 코드, 설문 문항 (★ 여기만 수정)
- `qr.html` — 학생용 링크의 QR코드를 만들어 주는 페이지

---

## 1단계 · Supabase 프로젝트 만들기 (무료, 약 5분)

1. https://supabase.com 접속 → GitHub 계정 등으로 로그인 → **New project** 생성.
   (Region은 `Northeast Asia (Seoul)` 권장, 비밀번호는 아무거나 정해 메모.)
2. 프로젝트가 준비되면 좌측 메뉴 **SQL Editor** → **New query**에 아래를 붙여넣고 **Run**.

```sql
-- 응답 저장 테이블
create table servqual_responses (
  id bigint generated always as identity primary key,
  created_at timestamptz default now(),
  session text not null,
  e_scores int[] not null,
  p_scores int[] not null,
  weights jsonb not null
);

-- 익명(학생)도 제출/조회/삭제 가능하도록 RLS 정책 설정
alter table servqual_responses enable row level security;

create policy "anyone can insert" on servqual_responses
  for insert to anon with check (true);
create policy "anyone can select" on servqual_responses
  for select to anon using (true);
create policy "anyone can delete" on servqual_responses
  for delete to anon using (true);

-- 실시간 구독 활성화
alter publication supabase_realtime add table servqual_responses;
```

> 참고: 위 정책은 수업 실습용으로 익명 접근을 폭넓게 허용한 것입니다. 외부에 장기간 공개하실 거면 나중에 정책을 좁히세요.

3. 좌측 **Project Settings → API** 로 이동해서 두 값을 복사해 둡니다.
   - **Project URL** (예: `https://abcd1234.supabase.co`)
   - **anon public** 키 (`Project API keys`의 `anon` `public`)

---

## 2단계 · config.js 에 값 입력

`config.js` 파일 맨 위 두 줄을 1단계에서 복사한 값으로 교체합니다.

```js
const SUPABASE_URL  = "https://abcd1234.supabase.co";   // ← 본인 Project URL
const SUPABASE_ANON = "eyJhbGciOi...";                  // ← 본인 anon public 키
const SESSION_CODE  = "2026-1";   // 강의/회차 구분용. 새 수업마다 바꾸면 데이터 분리됨
```

> anon 키는 공개되어도 되는 키입니다(브라우저에 노출되도록 설계된 키). RLS로 접근을 통제합니다. service_role 키는 절대 넣지 마세요.

---

## 3단계 · Vercel에 배포 (이미 쓰시는 방식대로)

이 폴더(`servqual-app`)를 통째로 배포하면 됩니다. 빌드 설정 없이 정적 파일로 동작합니다.

**방법 A — GitHub + Vercel (권장)**
1. 이 폴더를 GitHub 저장소로 push.
2. Vercel 대시보드 → **Add New → Project** → 해당 저장소 선택 → **Deploy**.
   (Framework Preset은 `Other`, 빌드 명령 비움.)

**방법 B — Vercel CLI**
```bash
cd servqual-app
vercel        # 배포
vercel --prod # 프로덕션 주소 확정
```

배포가 끝나면 두 주소가 생깁니다.
- 학생용: `https://(프로젝트).vercel.app/`  ← QR로 배포
- 교수용: `https://(프로젝트).vercel.app/dashboard.html`  ← 강의 화면에 띄움

---

## 4단계 · QR 만들기

배포된 학생용 주소를 `qr.html`에 입력하면 QR이 생성됩니다.
- 배포된 사이트에서 `https://(프로젝트).vercel.app/qr.html` 열기
- 학생용 주소를 입력 → 생성된 QR을 강의 슬라이드에 캡처해 넣거나 화면에 띄우기

---

## 수업 진행 순서 (요약)

1. 강의 화면에 **dashboard.html** 띄우기 (실시간 연결됨 표시 확인)
2. 학생들에게 **QR/링크** 안내 → 각자 휴대폰으로 22문항(기대·지각) 응답 + 중요도 배분 후 제출
3. 제출될 때마다 대시보드의 응답자 수·레이더·갭·IPA가 **자동 갱신**
4. 레이더에서 기대-지각 간격, 갭 막대, 점수표로 **차원별 갭 해석**
5. IPA 사분면과 가중 갭으로 **개선 우선순위** 논의

## 점검·문제 해결

- 미리 동작을 보고 싶으면 대시보드의 **"예시 데이터 8명 추가"** 버튼으로 화면을 채워 보세요.
- 수업 후 **"이 세션 응답 전체 삭제"**로 비웁니다. (회차를 바꾸려면 `SESSION_CODE`만 변경)
- 대시보드가 안 갱신되면: SQL의 `alter publication ... add table` 실행 여부, config.js 값, 브라우저 콘솔(F12) 오류를 확인하세요.
