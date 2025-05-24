# 💡 RecommendFragment

`RecommendFragment`는 사용자의 관심을 끌 수 있는 **추천 리포트**와 **인기 리포트**를 ViewPager2로 보여주는 화면입니다. 각각의 슬라이더는 자동 순환되며, Shimmer 없이 즉시 UI에 데이터를 표시하도록 설계되었습니다.

---

## ✅ 주요 기능 요약

| 기능                     | 설명 |
|--------------------------|------|
| 추천 리포트 ViewPager    | 상단 ViewPager2에 자동 순환 방식으로 추천 리포트 표시 |
| 인기 리포트 ViewPager    | 하단 ViewPager2로 인기 있는 리포트 슬라이드 제공 |
| 자동 슬라이딩            | 3초 간격으로 페이지 자동 변경 |
| API 통신                 | 추천/인기 리포트 모두 동일한 API에서 데이터 요청 |
| 더미 데이터 대체         | API 실패 시 더미 리포트로 대체 표시 |

---

## 🔧 주요 로직 설명

### 🛰 API 데이터 로드 - `fetchDataForRecommend()`

```java
OkHttpClient client = new OkHttpClient();
Request request = new Request.Builder().url(API_URL).build();
client.newCall(request).enqueue(new Callback() {
    @Override
    public void onResponse(Call call, Response response) throws IOException {
        List<Item> items = parseItemsFromJson(response.body().string());
        recommendAdapter.updateItems(items);
        startAutoSlide();
    }
});
```

- 추천 리포트 데이터를 비동기로 요청 후 어댑터에 반영하며 자동 슬라이더 시작

---

### 🔁 자동 슬라이더 구현 - `startAutoSlide()`

```java
Runnable sliderRunnable = () -> {
    recommendCurrentPage = (recommendCurrentPage + 1) % totalRecommendItems;
    recommendViewPager.setCurrentItem(recommendCurrentPage, true);

    rankCurrentPage = (rankCurrentPage + 1) % totalRankItems;
    rankViewPager.setCurrentItem(rankCurrentPage, true);

    sliderHandler.postDelayed(this, 3000);
};
sliderHandler.postDelayed(sliderRunnable, 3000);
```

- 추천/인기 ViewPager를 3초 간격으로 자동 전환하며 반복

---

### 📦 JSON 파싱 - `parseItemsFromJson()`

```java
JSONObject root = new JSONObject(jsonData);
JSONArray contents = root.getJSONArray("contents");
for (int i = 0; i < contents.length(); i++) {
    JSONObject obj = contents.getJSONObject(i);
    items.add(new Item(
        obj.getString("Category"),
        obj.getString("Title"),
        obj.getString("증권사"),
        obj.getString("PDF URL"),
        obj.getString("작성일"),
        obj.getString("Views"),
        obj.getString("Content"),
        obj.getString("PDF Content")
    ));
}
```

- API 응답으로 받은 JSON 배열을 `Item` 객체 리스트로 파싱

---

## 🔗 관련 클래스

- [`RecommendPagerAdapter`](./RecommendPagerAdapter.md): 추천 리포트 ViewPager 어댑터
- [`RankPagerAdapter`](./RankPagerAdapter.md): 인기 리포트 ViewPager 어댑터
- [`Item`](./Item.md): 리포트 데이터 클래스
- [`fragment_recommend.xml`](./fragment_recommend.xml): 화면 레이아웃 구성

---
