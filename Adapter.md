# 🧩 Adapter (ItemAdapter & ReportAdapter)

`ItemAdapter`와 `ReportAdapter`는 각각 홈 화면과 검색 화면의 RecyclerView에 데이터를 표시하기 위해 사용되는 어댑터입니다.

---

## ✅ 주요 기능 요약

| 어댑터명         | 설명 |
|------------------|------|
| `ItemAdapter`    | 홈 화면에서 리포트 리스트를 표시하며, 현재 재생 중인 항목을 하이라이팅함 |
| `ReportAdapter`  | 검색 화면에서 리포트 목록을 표시하고, 각 항목의 TTS 재생 및 즐겨찾기 기능을 제공 |

---

## 🔧 핵심 로직

### 📌 `ItemAdapter` - 항목 클릭 이벤트 처리

```java
holder.itemView.setOnClickListener(v -> {
    if (onItemClickListener != null) {
        onItemClickListener.onItemClick(item);
    }
});
```

- 사용자가 리스트 아이템을 클릭하면 콜백을 통해 해당 항목을 재생하도록 호출함

---

### 🎵 `ItemAdapter` - 재생 중인 항목 표시

```java
if (position == playingIndex) {
    holder.itemView.setBackgroundColor(ContextCompat.getColor(context, R.color.background_color));
}
```

- 현재 재생 중인 항목만 배경색을 바꾸어 표시해줌

---

### ▶️ `ReportAdapter` - TTS 재생 후 SimplePlayer로 이동

```java
ttsHelper.performTextToSpeech(item.getContent(), fileName, audioFile -> {
    if (audioFile != null && audioFile.exists()) {
        Intent intent = new Intent(context, SimplePlayerActivity.class);
        // 인텐트에 리포트 정보와 오디오 경로 담기
        context.startActivity(intent);
    }
});
```

- 검색된 리포트를 TTS로 변환 후 단독 재생 화면인 `SimplePlayerActivity`로 이동

---

### ⭐ `ReportAdapter` - 즐겨찾기(좋아요) 저장

```java
SharedPreferences.Editor editor = prefs.edit();
String key = "liked_" + item.getTitle();

if (newLikeState) {
    String json = gson.toJson(item);
    editor.putString(key, json);
} else {
    editor.remove(key);
}
editor.apply();
```

- 즐겨찾기 토글 시 SharedPreferences에 저장하거나 제거하여 상태를 유지함

---

## 🔗 관련 레이아웃

- `item_layout.xml` : HomeFragment의 각 리스트 항목 레이아웃
- `itembox.xml` : SearchFragment의 리스트 카드 UI 레이아웃

---
