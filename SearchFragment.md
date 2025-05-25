# 🔍 SearchFragment

`SearchFragment`는 사용자가 카테고리별로 리포트를 탐색하거나 키워드를 기반으로 리포트를 검색할 수 있도록 지원하는 화면입니다. `TabLayout`, `EditText`, `RecyclerView`, `Shimmer` 등을 활용하여 **탐색/검색 UI 및 경험**을 제공합니다.

---

## ✅ 주요 기능 요약

| 기능                 | 설명 |
|----------------------|------|
| 리포트 카테고리 필터 | 전체 / 종목 / 산업 탭에 따라 서버에서 리포트 분기 요청 |
| 검색 기능            | 키워드 입력 후 서버 검색 API 호출로 필터링된 리포트 제공 |
| 리스트 무한 스크롤   | 스크롤 하단 도달 시 자동으로 추가 로드 |
| 새로고침 지원        | SwipeRefreshLayout으로 전체 리포트 새로 불러오기 |
| 로딩 애니메이션      | ShimmerFrameLayout으로 로딩 중 UI 표시 |
| 더미 데이터           | 서버 응답 실패 시 더미 리포트로 예외 처리 |

![검색](https://github.com/user-attachments/assets/35e2cc84-1ad5-47a6-b29f-07f96a8a68a8)

---

## 🔧 주요 로직 설명

### 🧭 탭 필터 처리 - `setupTabListener()`

```java
tabLayout.addOnTabSelectedListener(new TabLayout.OnTabSelectedListener() {
    @Override
    public void onTabSelected(TabLayout.Tab tab) {
        filterItemsByTab(tab.getPosition()); // 전체, 종목, 산업 순
    }
});
```

---

### 🔎 검색 실행 - `performSearch()`

```java
searchButton.setOnClickListener(v -> {
    String query = searchInput.getText().toString().trim();
    if (!query.isEmpty()) {
        performSearch(query);
    }
});
```

---

### 🧩 무한 스크롤 구현

```java
recyclerView.addOnScrollListener(new RecyclerView.OnScrollListener() {
    @Override
    public void onScrolled(@NonNull RecyclerView recyclerView, int dx, int dy) {
        if (!isLoading && lastVisibleItem + 1 >= totalItemCount) {
            loadNextPage();
        }
    }
});
```

---

### 📦 서버 데이터 요청 및 반영

```java
client.newCall(request).enqueue(new Callback() {
    @Override
    public void onResponse(Call call, Response response) throws IOException {
        List<Item> items = parseJsonAndAddItems(response.body().string());
        requireActivity().runOnUiThread(() -> {
            reportAdapter.setItems(items);
            shimmerFrameLayout.setVisibility(View.GONE);
            recyclerView.setVisibility(View.VISIBLE);
        });
    }
});
```

---

### ✨ Shimmer 애니메이션 처리

```java
shimmerFrameLayout.startShimmer();
LinearLayout shimmerLayout = view.findViewById(R.id.shimmer_linear);
for (int i = 0; i < 5; i++) {
    View skeletonView = inflater.inflate(R.layout.itembox_skeleton, shimmerLayout, false);
    shimmerLayout.addView(skeletonView);
}
```

---

## 🔗 관련 클래스

- [`ReportAdapter`](./ReportAdapter.md): SearchFragment의 RecyclerView 어댑터
- [`Item`](./Item.md): 리포트 정보를 담는 데이터 클래스
- [`fragment_search.xml`](./fragment_search.xml): 화면 레이아웃 구성
