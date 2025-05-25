# ⚙️ PreferenceUtil 및 기타 유틸 클래스

`PreferenceUtil`은 앱 전반에서 사용하는 **SharedPreferences 기반의 로컬 저장소**를 관리하는 유틸리티 클래스입니다. 이외에도 프로젝트 내 기타 유틸 클래스를 간략히 요약합니다.

---

## ✅ 주요 기능 요약

| 기능 항목            | 설명 |
|---------------------|------|
| 값 저장 / 조회       | 문자열, 불리언 값의 저장 및 조회 지원 |
| 즐겨찾기 저장         | `"liked_"` prefix를 활용한 즐겨찾기 항목 관리 |
| 전체 초기화 기능      | `clearAll()`을 통해 모든 저장값 초기화 |
| 전체 항목 조회       | `getAll()`로 전체 저장 항목을 Map 형태로 반환 |

![플레이리스트 기능2](https://github.com/user-attachments/assets/9cee8b8b-e5d1-4c31-a3ba-a64da9c3dd35)

---

## 🔧 주요 로직

### 📌 SharedPreferences 초기화

```java
public static void init(Context context) {
    if (prefs == null) {
        prefs = context.getApplicationContext().getSharedPreferences(PREF_NAME, Context.MODE_PRIVATE);
    }
}
```

- 앱 시작 시 `Application` 또는 `SplashActivity` 등에서 한 번만 초기화합니다.

---

### 💾 문자열 저장 및 조회

```java
public static void saveString(String key, String value) {
    prefs.edit().putString(key, value).apply();
}

public static String getString(String key, String defaultValue) {
    return prefs.getString(key, defaultValue);
}
```

- 텍스트 기반의 데이터 저장 시 사용되며, 리포트 제목, 상태 정보 등에 활용됩니다.

---

### ✅ Boolean 저장 및 즐겨찾기 여부 확인

```java
public static void saveBoolean(String key, boolean value) {
    prefs.edit().putBoolean(key, value).apply();
}

public static boolean getBoolean(String key, boolean defaultValue) {
    return prefs.getBoolean(key, defaultValue);
}
```

- 예: 자동 로그인 여부, 좋아요 상태 저장 등

---

### 🧹 전체 초기화 및 개별 제거

```java
public static void clearAll() {
    prefs.edit().clear().apply();
}

public static void remove(String key) {
    prefs.edit().remove(key).apply();
}
```

- 로그아웃 시 전체 초기화 등에 사용됩니다.

---
