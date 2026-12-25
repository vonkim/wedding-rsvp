# 참석 의사 현황 (RSVP 관리자 페이지)

청첩장(https://vonkim.github.io/wedding-invitation/) 하단 "참석의사 표시하기"로 들어온 응답을
실시간으로 확인하는 페이지입니다. → **https://vonkim.github.io/wedding-rsvp/**

- 하객은 청첩장에서 참석/불참석 · 신랑측/신부측 · 성함 · 연락처만 입력합니다. 저장 완료 같은 안내는 뜨지 않습니다.
- 신랑·신부만 구글 계정으로 로그인해서 목록을 볼 수 있고, 응답이 들어오면 새로고침 없이 바로 표시됩니다.
- 데이터는 Firebase Firestore에 저장됩니다. (무료 요금제로 충분합니다)

## 최초 설정 (한 번만, 약 10분)

1. **Firebase 프로젝트 만들기**
   https://console.firebase.google.com → 프로젝트 추가 → 이름 아무거나(예: wedding-rsvp) → Google 애널리틱스는 꺼도 됨.

2. **웹 앱 등록 + 설정값 복사**
   프로젝트 개요 옆 톱니바퀴 → 프로젝트 설정 → 일반 → "내 앱" → `</>` (웹) → 앱 닉네임 입력 → 등록.
   화면에 나오는 `firebaseConfig = { apiKey: "...", ... }` 값을 복사해 둡니다.

3. **설정값 붙여넣기 (청첩장 저장소)**
   https://github.com/vonkim/wedding-invitation/edit/master/firebase-config.js 를 열고
   `window.FIREBASE_CONFIG = { ... }` 안의 값을 2번에서 복사한 값으로 바꾼 뒤 Commit.
   (관리자 페이지도 이 파일을 함께 읽으므로 한 곳만 고치면 됩니다. 반영까지 1~2분)

4. **Firestore 데이터베이스 만들기**
   왼쪽 메뉴 빌드 → Firestore Database → 데이터베이스 만들기 → 위치 `asia-northeast3 (Seoul)` → **프로덕션 모드**로 시작.

5. **보안 규칙 넣기**
   Firestore → 규칙 탭 → 내용을 전부 지우고 이 저장소의 `firestore.rules` 내용을 붙여넣기.
   아래쪽 `'groom@gmail.com'`, `'bride@gmail.com'` 을 **신랑·신부가 로그인에 쓸 구글 계정**으로 바꾼 뒤 게시.
   (여기 적힌 계정만 목록을 볼 수 있습니다. 계정은 몇 개든 추가 가능)

6. **구글 로그인 켜기**
   빌드 → Authentication → 시작하기 → 로그인 방법 → Google → 사용 설정 → 프로젝트 지원 이메일 선택 → 저장.

7. **도메인 허용**
   Authentication → 설정 → 승인된 도메인 → 도메인 추가 → `vonkim.github.io`

끝. 이제 https://vonkim.github.io/wedding-rsvp/ 에서 구글 로그인하면 응답이 실시간으로 보입니다.
청첩장에서 테스트로 한 번 응답해 보고, 관리자 페이지에서 ×로 지우면 됩니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 관리자 페이지 (구글 로그인, 실시간 목록, 검색/필터, CSV 내려받기, 삭제) |
| `firestore.rules` | Firestore 보안 규칙 (5번에서 붙여넣는 내용) |

## 자주 묻는 것

- **"조회 권한이 없습니다"** → 로그인한 구글 계정이 `firestore.rules`의 이메일 목록에 없는 경우입니다. 규칙에 추가하고 게시하세요.
- **"Firebase 설정이 아직 비어 있습니다"** → 3번이 안 됐거나 아직 GitHub Pages에 반영 전입니다. 1~2분 뒤 새로고침.
- **청첩장에서 응답해도 목록에 안 보임** → 3번 설정값 오타, 또는 4번 Firestore를 아직 안 만든 경우입니다. 청첩장에서 "전달에 실패했습니다"가 뜨는지 확인하세요.
