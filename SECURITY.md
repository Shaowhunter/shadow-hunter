# 보안 점검 노트 — Google API 키 (Firebase 웹 API 키)

_최종 점검: 2026-12-23_

## 1. 무엇이 걸렸나요?

- GitHub 비밀 검사(secret scanning) 알림: **Google API Key** — `index.html` 2206번째 줄, 커밋 `c87fbb20` (2026-12-20).
- 그 줄은 Firebase 웹 앱 설정(`FB_CONFIG`) 안의 `apiKey` 이고, 지금도 `game.html`의 `FB_CONFIG` 에 그대로 들어 있어요.
  (커밋 `9d89e86`에서 게임 본체가 `index.html` → `game.html` 로 옮겨가면서 자리만 옮겨졌어요. 키 값은 처음부터 지금까지 같은 키예요.)
- 키 종류: **Firebase 웹 API 키** (프로젝트 `shadowhunter-c6529`).
  - Gemini / Maps / Places 같은 서버용 비밀 키가 **아니에요**.
  - Firebase 공식 문서에도 웹 API 키는 "비밀 값이 아니라 앱을 식별하는 공개 정보"로 설명돼요. 브라우저에서 Firebase 인증·Firestore에 붙을 때 꼭 필요해요.
- 전체 git 히스토리(첫 커밋 `c87fbb20`부터 지금까지 26개 커밋)를 훑어 확인한 결과, 다른 종류의 비밀 값(서비스 계정 키, `-----BEGIN PRIVATE KEY-----`, `sk-…`, `ghp_…`, `GOCSPX-…`, `AKIA…`)은 **없었어요**.
  (`dc0fc89`의 `game.html`에 우연히 글자 `AIza`가 들어간 곳이 하나 있는데, 캐릭터 그림 base64 데이터 안의 글자라 키가 아니에요.)

## 2. 지금 상태 (2026-12-23 점검)

- 이 키는 지금도 브라우저 밖(Referer 없는 요청)에서 `identitytoolkit.googleapis.com` 에 그대로 응답해요.
  → **HTTP 리퍼러 제한이 아직 걸려 있지 않은 것으로 보여요.**
- Firebase 인증에 허용된 도메인에는 `shaowhunter.github.io`, `shadowhunter-c6529.firebaseapp.com`, `shadowhunter-c6529.web.app`, `localhost` 가 들어 있어요.
- 이 키로 할 수 있는 일: Google/이메일 로그인 요청 보내기, (보안 규칙이 허용하는 경우에만) Firestore 읽기·쓰기.
  보안 규칙이 막고 있지 않은 데이터는 키를 아는 누구나 접근할 수 있어요. 또 키를 악용해 로그인 요청을 대량으로 보내면 무료 사용량을 소모시킬 수 있어요.

## 3. 코드는 왜 지우지 않았나요?

`FB_CONFIG` 를 지우면 아래 기능이 **모두 멈춰요**.

- Google 로그인 · 이메일 로그인 / 로그아웃 / 회원 탈퇴
- 클라우드 저장(기기 바뀌어도 이어하기)
- 랭킹, 대전 기록
- 거래소
- 채팅, 건의함
- 일반 레이드 · 월드 보스 · 균열 기록

그래서 키는 그대로 두고(동작 유지), 이 문서와 `game.html` 주석으로 관리 방법을 남겼어요.

## 4. 사용자가 Google Cloud Console에서 해 주실 일

> 콘솔: <https://console.cloud.google.com/apis/credentials> → 프로젝트 **shadowhunter-c6529** 선택 → **API 및 서비스 → 사용자 인증 정보** → 브라우저 키(이 프로젝트의 Firebase 웹 API 키) 클릭

### 4-1. HTTP 리퍼러 제한 (가장 중요)

1. **애플리케이션 제한사항** → **HTTP 리퍼러** 선택
2. **웹사이트 추가** 로 아래를 하나씩 넣기
   - `https://shaowhunter.github.io/shadow-hunter/*`  ← 게임이 열리는 주소
   - `https://shadowhunter-c6529.firebaseapp.com/*`  ← Google 로그인 팝업이 거치는 주소
   - `https://shadowhunter-c6529.web.app/*`          ← (같은 Firebase 호스팅 주소, 쓰면 추가)
   - `http://localhost/*`                            ← (내 컴퓨터에서 테스트할 때만, 안 쓰면 빼도 됨)
3. **저장** → 반영까지 몇 분 걸릴 수 있어요.

### 4-2. API 제한

같은 화면의 **API 제한사항** → **키 제한** → **선택한 API만** → 아래 체크:

- Identity Toolkit API (`identitytoolkit.googleapis.com`)
- Cloud Firestore API (`firestore.googleapis.com`)
- Token Service API (`securetoken.googleapis.com`)

로그인 후에 `auth/requests-from-referer` 나 `PERMISSION_DENIED` 가 나면 콘솔 오류 메시지에 적힌 API를 추가하고, 브라우저 캐시를 지우고 다시 시도해 주세요.

### 4-3. 적용 후 꼭 해 볼 확인

- Google 로그인 → 랭킹 보이기 → 클라우드 저장/불러오기 → 거래소 목록 → 채팅 전송
- 스마트폰(사파리/카카오톡 밖 브라우저)에서도 한 번

### 4-4. 보안 규칙 · App Check (권장)

- **Firestore 보안 규칙**: 이 저장소 루트의 `firestore.rules` 가 게임이 실제로 쓰는 8개 컬렉션(`users`, `saves`, `ranks`, `market`, `chat`, `feedback`, `wbd`, `rdd`)과 현재 4직업(`scy`, `dua`, `ice`, `thu`)을 모두 반영한 최신 통합본이에요. Firebase 콘솔 → 프로젝트 **shadowhunter-c6529** → **Firestore Database → 규칙(Rules)** 탭에서 기존 내용을 지우고 `firestore.rules` 파일 전체를 붙여 넣은 뒤 **[게시(Publish)]** 를 눌러 배포해 주세요(배포 전에는 이전 규칙이 그대로 적용돼 건의함·월드 보스·레이드·채팅·거래소가 막힐 수 있어요). 예전 별도 저장소 `shadowhunter` 의 초안은 더 이상 쓰지 않아요.
- **Realtime Database 보안 규칙**: 친구와 실시간 1:1 대전에만 써요. 이 저장소 루트의 `database.rules.json` 전체를 Firebase 콘솔 → **Realtime Database → 규칙** 탭에 붙여 넣고 **[게시]** 해 주세요. 로그인한 사람만 쓸 수 있고, 방은 방장 본인만, 조작은 그 방에 들어간 사람만 보낼 수 있어요.
- **App Check** (선택): Firebase 콘솔 → App Check → 웹 앱 등록(reCAPTCHA Enterprise) 후 Firestore·인증에 "적용". 키를 복사해 간 사람이 아닌, 진짜 앱에서 온 요청만 통과하게 막아 줘요.

### 4-5. 알림을 닫고 싶다면

- 위 4-1 · 4-2 를 걸었다면: GitHub → Security → Secret scanning → 알림에서 **Dismiss** → 사유 "Used in tests"(또는 "False positive")로 닫아도 돼요.
- 키를 새 것으로 바꾸고 싶다면:
  1. Google Cloud Console → 사용자 인증 정보 → 키 재생성(또는 새로 만들기)
  2. Firebase 콘솔 → 프로젝트 설정 → 내 앱 → 웹 앱 설정의 `apiKey` 를 복사해 `game.html` 의 `FB_CONFIG.apiKey` 에 붙여넣기 → 배포
  3. GitHub 알림을 "Revoked" 로 닫기
- 다만 다시 만든 키도 `game.html` 에는 들어가므로 **4-1 · 4-2 제한은 새 키에도 걸어 주세요.**
- 과거 커밋에서 키를 없애려면 히스토리를 다시 쓰고 강제 푸시해야 해서 위험해요. (이미 공개된 키는 히스토리에서 지워도 소용없으니) 제한을 거는 쪽을 권해요.
