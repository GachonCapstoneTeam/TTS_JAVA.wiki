# 🏠 HomeFragment

`HomeFragment`는 홈 화면에서 사용자에게 **최신 리포트 목록**을 보여주고, TTS 기반의 **오디오 재생 기능**을 제공합니다. 또한 Shimmer 로딩, 리포트 필터링, 오디오 플레이어 UI 조작 등 다양한 기능을 수행합니다.

---

## ✅ 주요 기능 요약

| 기능                    | 설명 |
|-------------------------|------|
| 리포트 리스트 표시      | 서버에서 최신 리포트를 받아 RecyclerView에 표시 |
| TTS 오디오 재생         | 항목 클릭 시 TTS 변환 후 오디오 재생 |
| 사용자 인터랙션         | 재생/일시정지, 이전/다음 트랙, 전체화면 재생 지원 |
| 즐겨찾기 필터링         | SharedPreferences 기반 즐겨찾기 필터 표시 |
| 로딩 애니메이션         | 서버 응답 전 Shimmer로 로딩 중 UI 표시 |
| 오디오 진행 표시        | SeekBar로 오디오 재생 시간 표시 및 제어 |

---

## 🔧 주요 로직 설명

### 📌 서버 데이터 요청 - `fetchDataFromServer()`

```java
OkHttpClient client = new OkHttpClient();
Request request = new Request.Builder().url(url).get().build();
client.newCall(request).enqueue(new Callback() {
    @Override
    public void onResponse(Call call, Response response) throws IOException {
        String jsonResponse = response.body().string();
        List<Item> items = parseAndSetData(jsonResponse);
        // UI 업데이트는 main thread에서 수행
    }
});
```

- OkHttp를 사용하여 비동기로 리포트 데이터를 요청하고, JSON 응답을 파싱하여 리스트에 반영합니다.

---

### ▶️ 오디오 재생 처리 - `playTrackAtIndex()`

```java
ttsHelper.performTextToSpeech(item.getContent(), filename, audioFile -> {
    if (audioFile.exists()) {
        audioService.prepareAudio(audioFile.getAbsolutePath(), 0, true);
    }
});
```

- 클릭된 항목의 텍스트를 TTS로 오디오 파일로 변환한 뒤, `AudioService`를 통해 재생합니다.

---

### ⭐ 즐겨찾기 항목 불러오기 - `loadLikedItemsFromPrefs()`

```java
SharedPreferences prefs = requireContext().getSharedPreferences("MyPrefs", Context.MODE_PRIVATE);
for (Map.Entry<String, ?> entry : prefs.getAll().entrySet()) {
    if (entry.getKey().startsWith("liked_")) {
        Item item = gson.fromJson(entry.getValue().toString(), Item.class);
        likedItems.add(item);
    }
}
```

- SharedPreferences에서 키 이름이 `"liked_"`로 시작하는 데이터를 불러와 리스트를 구성합니다.

---

### 🎧 SeekBar UI 업데이트

```java
audioService.setProgressUpdateListener((current, total) -> {
    seekBar.setProgress((int)((current / (float) total) * 100));
});
```

- 오디오 재생 시간에 따라 SeekBar를 주기적으로 업데이트하여 진행 상태를 시각화합니다.

---

### ✨ Shimmer 애니메이션 처리

```java
ShimmerAdapter shimmerAdapter = new ShimmerAdapter(5);
recyclerView.setAdapter(shimmerAdapter);
shimmerLayout.startShimmer();
```

- 데이터를 로드하는 동안 `ShimmerAdapter`로 스켈레톤 뷰를 보여주고, 로딩 완료 시 실제 어댑터로 교체합니다.

---

## 🔗 관련 클래스

- [`ItemAdapter`](./ItemAdapter.md): 홈 화면 리스트를 위한 어댑터
- [`AudioService`](./AudioService.md): 재생 상태 유지 및 오디오 컨트롤 처리
- [`TTSHelper`](./TTSHelper.md): 텍스트를 MP3로 변환해주는 헬퍼 유틸리티

---
