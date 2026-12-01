# 키워라! 내 안의 쁘띠

픽셀 육성 시뮬레이션 게임. 정적 HTML/CSS/JavaScript로 동작하며, 인터넷 연결 없이도 로컬 기록과 엔딩 앨범을 사용할 수 있습니다. Supabase를 설정하면 성장 저장 데이터와 엔딩 앨범이 계정에 연결된 익명 프로필로 동기화됩니다.

## 로컬 실행

`index.html`을 브라우저에서 엽니다. Supabase를 설정하지 않아도 게임은 LocalStorage로 동작합니다. 외부 CDN과 Supabase를 사용하는 기능은 인터넷 연결이 필요합니다.

## Supabase 설정

1. 프로젝트 `fgdnhqjteoolaghuclhn`에서 Authentication의 Anonymous Sign-Ins를 활성화합니다.
2. SQL Editor에서 [`supabase/schema.sql`](supabase/schema.sql)을 실행합니다.
3. 프로젝트 URL과 anon/publishable key를 [`supabase-config.js`](supabase-config.js)에 입력합니다. `service_role` 키는 브라우저 코드에 넣지 않습니다.
4. 인증 메일 없이 즉시 가입하려면 Supabase Authentication 설정에서 이메일 확인(Confirm email)을 비활성화합니다. 이 설정이 켜져 있으면 Supabase가 세션을 발급하지 않아 가입 직후 게임을 시작할 수 없습니다.

테이블은 RLS를 사용하며 로그인한 사용자의 저장 데이터와 엔딩만 읽고 쓸 수 있습니다. 게임은 이메일과 비밀번호 로그인 및 회원가입을 제공합니다.

## Vercel 배포

GitHub 저장소를 Vercel에 연결하면 이후 `main` 브랜치에 푸시할 때마다 자동 배포됩니다. Framework Preset은 **Other**, Build Command는 비우고 Output Directory는 `.`으로 둡니다. `index.html`, `portfolio.js`, `supabase-config.js`가 같은 디렉터리에 배포되어야 합니다.

## 주요 기능

- 캐릭터 선택, 픽셀 성장 장면, 25개 활동과 직업 엔딩
- 호흡 게임의 실제 초록 신호, 반복 숫자 입력을 허용하는 기억 게임, Web Audio 기반 청각 게임
- 정답을 단정하지 않는 가치관 기록과 다양한 스탯을 함께 반영하는 직업 추천
- 날짜별 성장 일기 및 메모, 엔딩 앨범
- LocalStorage 오프라인 저장 및 선택적 Supabase 동기화
