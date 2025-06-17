# 프로젝트 개요

## 🔍 프로젝트 설명

**TalkStock**은 증권사 리포트를 요약 제공하고, 이를 **TTS(Text-to-Speech)**로 변환해  
**언제 어디서나 핸즈프리로 청취**할 수 있는 Android 기반 모바일 앱입니다.  
이동 중이거나 글을 읽기 어려운 상황에서도 **쉽게 정보를 습득**할 수 있도록 설계되었습니다.

---

## 🎯 개발 목표

- 증권 리포트를 음성으로 변환해 **이동 중에도 편리한 정보 청취** 제공  
- 초보자도 이해하기 쉬운 **요약 중심의 직관적인 UI 제공**  
- **좋아요 기반 재생목록**, **추천 콘텐츠**, **이어듣기 기능** 등 사용자 맞춤 기능 제공  
- **정보 접근성과 편의성 향상**을 통한 리포트 소비 방식 개선

---

# 앱 구조 및 아키텍처

## 📱 주요 화면 구성

TalkStock은 총 **4개의 핵심 화면(Activity/Fragment)**으로 구성됩니다:

| 화면 구성 | 설명 |
|-----------|------|
| `SplashActivity` | 자동 로그인 여부 확인 및 초기 진입 |
| `LoginActivity` / `SignUpActivity` | 이메일 또는 Google 계정 기반 로그인/회원가입 |
| `basic_layout` | 앱 메인 화면 (Bottom Navigation + ViewPager2) |
| `HomeFragment` | TTS 기반 오디오 플레이어 및 좋아요 목록 |
| `SearchFragment` | 리포트 검색 및 필터 기능 |
| `RecommendFragment` | 추천/인기 리포트 슬라이드 뷰 |
| `OriginalActivity` | 전체 리포트 본문 + 오디오 재생 화면 |
| `SimplePlayerActivity` | 검색 결과 단일 리포트 플레이 화면 |

---

## 🧭 화면 전환 흐름

![메뉴 구조도](https://github.com/user-attachments/assets/ae334544-bde7-4b51-b090-2eb35b6ab4e0)

---

## 📦 아키텍처 개요

TalkStock은 **단일 Activity - 다중 Fragment 구조**로 설계되며, 다음과 같은 방식으로 데이터 흐름이 이루어집니다:

- **Fragment 간 전환**: `ViewPager2 + BottomNavigationView`를 통해 구현
- **데이터 통신**: `OkHttp + REST API`로 서버 데이터 요청
- **로컬 저장**: `SharedPreferences` 기반으로 좋아요/자동로그인 정보 저장
- **TTS 변환**: `Google TTS`를 통해 mp3 파일 생성 후 캐시 디렉토리에 저장
- **오디오 재생 서비스**: `ForegroundService`를 통해 Fragment/Activity 간 이어듣기 유지
- **UI 동기화**: `LocalBroadcastManager`를 통해 좋아요 상태 반영 등 처리


### 시스템 아키텍처
![시스템 아키텍처](https://github.com/user-attachments/assets/b2a273e7-052a-4b91-aa32-f01c33e791f9)

---

## 🗂️ 저장 구조 요약

| 항목 | 방식 | 설명 |
|------|------|------|
| 로그인 정보 | Firebase Auth | 이메일 / Google 로그인 |
| 좋아요 목록 | SharedPreferences | `"liked_리포트제목"` 형태로 저장 |
| 자동 로그인 여부 | SharedPreferences | `isLoggedIn = true` |
| 음성 파일 | Internal Cache | `파일명.mp3` 형태로 저장 |
| TTS 캐시 | Google TTS | 변환 후 캐시된 파일로 재생 |

---

## 📌 기타

- 모든 네트워크 실패 시 `더미 데이터`로 fallback 처리
- Shimmer UI 로딩 구현 (Home / Search / Recommend)
- 실시간 재생 상태 반영을 위해 `AudioService`에서 콜백 처리 및 UI 갱신

# 📲 화면별 기능 요약

TalkStock은 사용자 편의성과 정보 접근성을 고려해 **핵심 화면 중심으로 설계**되었습니다.  
각 화면은 독립적인 역할을 가지며, 아래와 같이 구성됩니다:

> 🔍 상세 화면: ['기능 요약'](화면별-기능-상세-설명)

---

## 🏠 HomeFragment

| 기능 | 설명 |
|------|------|
| 오디오 플레이어 UI | 리포트 제목 / 증권사 / 재생 시간 표시 |
| TTS 재생 | 리포트 내용을 Google TTS로 변환해 mp3 재생 |
| 이어듣기 | 다른 Fragment 또는 Activity 이동 후에도 재생 지속 |
| 좋아요 기반 필터 | "내 목록" 버튼 클릭 시 좋아요한 리포트만 표시 |
| Top10/최신 목록 전환 | 버튼 클릭으로 서버 또는 더미 데이터 전환 |
| Shimmer 로딩 | 서버 통신 중 로딩 애니메이션 적용 |
> 🔍 상세 로직: [`HomeFragment`](HomeFragment)
---

## 🔍 SearchFragment

| 기능 | 설명 |
|------|------|
| 리포트 검색 | 검색어 입력 시 서버 API 요청으로 결과 조회 |
| 카테고리 필터 | 전체 / 종목 / 산업 탭으로 분류 조회 |
| 좋아요 / TTS | 개별 리포트 카드에서 좋아요 등록 및 TTS 재생 가능 |
| Pull to Refresh | 스와이프 시 최신 데이터 새로 불러오기 |
| Shimmer 로딩 | 초기 또는 갱신 중 로딩 애니메이션 표시 |

---

## 🎧 RecommendFragment

| 기능 | 설명 |
|------|------|
| 추천 리포트 슬라이드 | ViewPager2로 자동 슬라이딩 방식 구현 |
| 인기 리포트 카드 | 하단에 랭킹 기반 카드 나열 |
| Dot Indicator 제한 | 추천 슬라이드 인디케이터 최대 5개로 제한 |
| 서버 연결 실패 시 fallback | 더미 데이터 자동 로드 처리 |

---

## 🎼 OriginalActivity

| 기능 | 설명 |
|------|------|
| 리포트 전문 보기 | TTS 재생 중 전체 리포트 본문 표시 |
| 오디오 재생 컨트롤 | SeekBar / Play / Pause / 다음 / 이전 트랙 지원 |
| 이어듣기 | HomeFragment와 같은 트랙 정보 공유 |
| 전체 ItemList 전달 | `Intent`로 itemList와 현재 index 전달받음 |

---

## ▶️ SimplePlayerActivity

| 기능 | 설명 |
|------|------|
| 검색 결과 단일 리포트 재생 | SearchFragment에서 TTS 버튼 클릭 시 진입 |
| 독립적 TTS 재생 | HomeFragment/OriginalActivity와 분리된 재생 구조 |
| 최소 UI 구성 | 제목, 날짜, 증권사, SeekBar만 표시 |

---

## 👤 LoginActivity / SignUpActivity

| 기능 | 설명 |
|------|------|
| 이메일 로그인/회원가입 | Firebase Auth 기반으로 처리 |
| Google 로그인 | GoogleSignInClient와 Firebase 연동 |
| 자동 로그인 처리 | SplashActivity에서 현재 로그인 상태 체크 후 바로 진입 가능 |

---

## 🧊 SplashActivity

| 기능 | 설명 |
|------|------|
| 초기 로딩 화면 | 앱 실행 시 1초간 로고 노출 |
| 자동 로그인 여부 확인 | 로그인 정보 존재 시 바로 main으로 이동 |
| SharedPreferences 초기화 | PreferenceUtil에서 로그인 상태 로드

---

## 🕸️ Report Crawling 요약

| 구분 | 종목분석 리포트 크롤링  | 산업분석 리포트 크롤링  |
|------|-----------------------------------------------|--------------------------------------------------|
| **크롤링 대상** | 종목별 리포트 | 업종별 리포트 |
| **주요 식별 항목** | 종목명 (`종목명`), 종목 코드 (`코드`) | 업종명 (`업종`) |
| **증권사 필터링** | `SECURITIES_CONFIGS` 기준으로 필터링 | 동일하게 `SECURITIES_CONFIGS` 기준 |
| **상세 본문 추출** | HTML 상세 페이지 크롤링 (`fetch_report_details`) | 동일 |
| **결과 저장 항목** | 종목명, 코드, 업종, 제목, 증권사, 작성일, 조회수, 본문, PDF 콘텐츠 | 업종, 제목, 증권사, 작성일, 조회수, 본문, PDF 콘텐츠 |
| **종목명/업종 구분** | 종목명 기반으로 업종을 매핑  | 업종명이 직접 표기됨 |
| **반환 형식** | `List[Dict[str, str]]` 형태의 리포트 정보 리스트 | `List[Dict[str, str]]` 형태의 리포트 정보 리스트 |


---
다음 페이지로 넘어가려면 👉 **[화면별 기능 상세 설명 및 로직 분석](화면 별 기능 상세 설명)**

# API 연동 요약

TalkStock 앱은 Django 기반 백엔드 서버와 REST API를 통해 통신합니다.  
프론트엔드에서는 `OkHttpClient`를 사용하여 요청하며, JSON 응답을 파싱합니다.

![시스템 구성도](https://github.com/user-attachments/assets/067d1881-415a-4f9e-b523-bf0e186619da)

---

## 📬 API 요청 방식 요약

| 기능 | HTTP Method | 엔드포인트 | 설명 |
|------|-------------|------------|------|
| 전체 리포트 목록 조회 | GET | `/textload/content` | 메인 홈화면 최신 리포트 로딩 |
| 종목(기업) 리포트 조회 | GET | `/textload/stock` | SearchFragment 기업 탭용 |
| 산업 리포트 조회 | GET | `/textload/industry` | SearchFragment 산업 탭용 |
| 검색 | GET | `/textload/search/?q={query}` | SearchFragment 검색 기능 |
| 추천 리포트 | GET | `/textload/content/` | RecommendFragment 상단 슬라이드 |
| 인기 리포트 | GET | `/textload/content/` | RecommendFragment 하단 카드 (임시 동일 엔드포인트 사용) |
| 로그인 (직접연결 시) | POST | `/api/login/` | JSON `{user_id, password}` 전송 |

> 🔗 각 엔드포인트의 파라미터, 응답 포맷 등은 [백엔드 문서](https://github.com/your-backend-repo/wiki/API-문서) 참조

---

## 🛠️ 연동 흐름 예시 (예: 홈 최신 목록)

```java
OkHttpClient client = new OkHttpClient();
String url = "http://10.0.2.2:8000/textload/content";

Request request = new Request.Builder()
        .url(url)
        .get()
        .build();

client.newCall(request).enqueue(new Callback() {
    @Override
    public void onFailure(Call call, IOException e) {
        // 실패 시 더미 데이터 로딩
    }

    @Override
    public void onResponse(Call call, Response response) throws IOException {
        String json = response.body().string();
        // JSON 파싱 후 RecyclerView 갱신
    }
});
```
---

## 🧪 로컬 테스트 시 주의사항

- Android Emulator에서는 **`localhost` 대신 `10.0.2.2`** 사용해야 서버와 통신 가능
- HTTPS가 아닌 HTTP 사용 시, `network_security_config.xml` 설정 필요

```xml
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
          <domain includeSubdomains="true">10.0.2.2</domain>
    </domain-config>
</network-security-config>
```
- Django 서버가 실행 중인지 항상 확인할 것 (python manage.py runserver)

---

## 🧾 기타 참고 사항

* 서버 통신 실패 시 → 더미 데이터로 자동 fallback 처리
* 모든 API 요청은 비동기 처리 (enqueue) 되어 UI thread를 차단하지 않음
* 데이터 로딩 중에는 Shimmer 애니메이션으로 사용자에게 피드백 제공
* Fragment의 onDestroyView()에서 네트워크 요청이나 핸들러를 제거해 메모리 누수 방지

---

# 사용자 인증 흐름

TalkStock 앱은 Firebase Authentication을 기반으로 **이메일/비밀번호 로그인**과 **Google 계정 로그인** 기능을 제공합니다.  
또한 Splash 화면에서 자동 로그인 여부를 판단하여 **로그인 유지 상태**를 관리합니다.

---

## ✅ 이메일/비밀번호 로그인

- 사용자가 이메일과 비밀번호 입력
- Firebase Auth의 `signInWithEmailAndPassword(email, password)` 호출
- 성공 시 `basic_layout`(메인 화면)으로 이동

```java
mAuth.signInWithEmailAndPassword(email, password)
     .addOnCompleteListener(task -> {
         if (task.isSuccessful()) {
             FirebaseUser user = mAuth.getCurrentUser();
             updateUI(user); // → main 화면으로 전환
         }
     });
```
---

## 🔎 Google 계정 로그인
* Google Sign-In 버튼 클릭 시 Google 계정 선택
* 선택한 계정의 ID 토큰을 Firebase에 인증 요청
* 신규 유저인 경우 Firebase Realtime Database에 닉네임 등록

```java
AuthCredential credential = GoogleAuthProvider.getCredential(idToken, null);
mAuth.signInWithCredential(credential)
     .addOnCompleteListener(task -> {
         if (task.isSuccessful()) {
             FirebaseUser user = mAuth.getCurrentUser();
             // 새 유저라면 DB에 추가
             if (task.getResult().getAdditionalUserInfo().isNewUser()) {
                 saveGoogleUserToDatabase(user);
             }
             updateUI(user); // → main 화면으로 전환
         }
     });
```
---

## 🚀 자동 로그인 (SplashActivity)
* 앱 실행 시 SplashActivity에서 로그인 상태 확인 후 화면 전환:
* 로그인 정보가 있으면 → 바로 basic_layout으로 이동
* 없으면 → LoginActivity로 이동
```java
FirebaseUser currentUser = FirebaseAuth.getInstance().getCurrentUser();
if (currentUser != null) {
    startActivity(new Intent(SplashActivity.this, basic_layout.class));
} else {
    startActivity(new Intent(SplashActivity.this, LoginActivity.class));
}
```
---

## 🔓 로그아웃
* basic_layout 상단 로그아웃 버튼 클릭 시:
  * Firebase 로그아웃
  * Google 로그아웃 (사용한 경우만)
  * SharedPreferences 초기화
  * LoginActivity로 이동
```java
FirebaseAuth.getInstance().signOut();
googleSignInClient.signOut().addOnCompleteListener(task -> {
    PreferenceUtil.clearAll(); // SharedPreferences 초기화
    startActivity(new Intent(this, LoginActivity.class));
    finish();
});
```
---

## 🧭 사용자 인증 흐름 요약

![로그인 및 추천](https://github.com/user-attachments/assets/e2aa0527-2750-46d6-b0e4-133419aa7f99)

---

## 🔑 참고
* Firebase Realtime Database에 사용자 정보 저장 시 사용자 UID를 기준으로 저장됨
* 인증 상태는 앱 재시작 후에도 Firebase가 자동 유지
* 로그아웃 시 앱의 모든 세션 및 SharedPreferences 초기화됨

---

# 사용 기술 스택

TalkStock는 Android 기반의 증권 리포트 오디오 요약 앱으로,  
프론트엔드는 Java 기반 Android Studio, 백엔드는 Django + Firebase를 활용하였습니다.

---

## 📱 프론트엔드 (Android)

| 항목 | 기술 | 설명 |
|------|------|------|
| 언어 | Java | Android 앱 개발 주 언어 |
| IDE | Android Studio | 앱 UI 및 기능 구현 |
| UI 구성 | ConstraintLayout, RecyclerView, ViewPager2 | 유연한 레이아웃 및 리스트 구성 |
| 애니메이션 | Facebook Shimmer | 데이터 로딩 중 스켈레톤 UI 표시 |
| 오디오 처리 | Android `MediaPlayer`, TTSHelper | 텍스트를 음성으로 변환해 재생 |
| 데이터 저장 | SharedPreferences | 좋아요 목록, 자동 로그인 상태 저장 |
| API 통신 | OkHttp + JSON | 백엔드 서버와 HTTP 통신 처리 |
| 이미지 및 스타일 | VectorDrawable, Custom drawable | 아이콘 및 버튼 스타일링 |

---

## 🔐 인증 및 사용자 관리

| 항목 | 기술 | 설명 |
|------|------|------|
| 로그인 | Firebase Authentication | 이메일/비밀번호, Google 로그인 지원 |
| 자동 로그인 | Firebase + SharedPreferences | 앱 실행 시 사용자 상태 확인 |
| 로그아웃 | Firebase SignOut + GoogleSignInClient | 완전한 세션 정리 처리 |

---

## ☁ 백엔드 (요약)

| 항목 | 기술 | 설명 |
|------|------|------|
| 언어 | Python | 크롤링에 비교적 간단한 언어 사용 |
|IDE | phCham / vsCode |크롤링, 추천, TTS 구현 |
| TTS | Google Cloud Speech API | Google TTS를 사용하여 음성 제공 |
| 서버 | Python (3.10+) | API 로직 처리 및 응답 제공 |
| DB | mongoDB / mySQL / Firebase Realtime DB | 사용자 정보 및 리포트 저장 |
| 요약 기능 | GPT API (OpenAI) | 리포트 요약 자동화 처리 |

---

## 🧪 테스트 및 기타

| 항목 | 도구 | 설명 |
|------|------|------|
| 테스트 기기 | Android Emulator (Pixel 5, API 30+) | 기본 개발 및 테스트 환경 |
| 서버 환경 | localhost (`10.0.2.2`) | 안드로이드 에뮬레이터 기준 로컬 개발 |
| 버전 관리 | Git + GitHub | 팀 협업 및 코드 관리 |

---

## 📦 라이브러리 목록 (build.gradle)

```gradle
    implementation ("com.squareup.okhttp3:okhttp:4.9.2")
    implementation ("com.google.android.material:material:1.9.0")
    implementation ("com.squareup.retrofit2:retrofit:2.6.4")
    implementation ("com.squareup.retrofit2:converter-gson:2.6.4")
    implementation ("androidx.viewpager2:viewpager2:1.0.0")
    implementation ("com.tbuonomo:dotsindicator:5.0")
    implementation ("com.facebook.shimmer:shimmer:0.5.0")
    implementation(platform("com.google.firebase:firebase-bom:33.12.0"))
    implementation("com.google.firebase:firebase-analytics")
    implementation("com.google.android.gms:play-services-auth:21.2.0")
    implementation("com.google.firebase:firebase-auth")
    implementation("com.google.firebase:firebase-firestore")
```