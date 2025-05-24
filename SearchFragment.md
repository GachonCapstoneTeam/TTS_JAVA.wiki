### 🔍 SearchFragment 주요 로직 정리

---

#### 1. 탭 필터링 기능

- **기능 설명**: 사용자가 상단의 `TabLayout`에서 "전체", "종목", "산업"을 선택하면 해당 카테고리에 맞는 리포트를 서버에서 불러옵니다.
- **핵심 메서드**: `setupTabListener()`, `fetchItemsFromServer(String category)`
- **관련 코드**:
  ```java
  tabLayout.addOnTabSelectedListener(new TabLayout.OnTabSelectedListener() {
      @Override
      public void onTabSelected(TabLayout.Tab tab) {
          filterItemsByTab(tab.getPosition());
      }
  });

  private void filterItemsByTab(int tabPosition) {
      switch (tabPosition) {
          case 0: fetchItemsFromServer("all"); break;
          case 1: fetchItemsFromServer("stock"); break;
          case 2: fetchItemsFromServer("industry"); break;
      }
  }
  ```

---

#### 2. 검색 기능

- **기능 설명**: 검색창에 키워드를 입력 후 버튼 클릭 또는 키보드의 검색 액션을 통해 관련 리포트를 검색합니다.
- **핵심 메서드**: `performSearch(String query)`, `fetchItemsFromServer("all")`
- **관련 코드**:
  ```java
  searchButton.setOnClickListener(v -> {
      String query = searchInput.getText().toString().trim();
      if (!query.isEmpty()) performSearch(query);
  });

  private void performSearch(String query) {
      currentQuery = query;
      fetchItemsFromServer("all");
  }
  ```

---

#### 3. API 데이터 로딩 및 처리

- **기능 설명**: 서버 API를 통해 데이터를 비동기적으로 가져오고, 파싱하여 RecyclerView에 표시합니다.
- **핵심 메서드**: `fetchItemsFromServer()`, `parseJsonAndAddItems()`
- **관련 코드**:
  ```java
  Request request = new Request.Builder().url(url).build();

  client.newCall(request).enqueue(new Callback() {
      @Override
      public void onResponse(Call call, Response response) throws IOException {
          if (response.isSuccessful()) {
              String jsonResponse = response.body().string();
              List<Item> items = parseJsonAndAddItems(jsonResponse);
              requireActivity().runOnUiThread(() -> {
                  reportAdapter.setItems(items);
                  shimmerFrameLayout.stopShimmer();
              });
          }
      }
  });
  ```

---

#### 4. Shimmer 로딩 처리

- **기능 설명**: 데이터가 로드되기 전까지 사용자는 스켈레톤 UI로 로딩 상태를 확인할 수 있습니다.
- **관련 코드**:
  ```java
  shimmerFrameLayout.startShimmer();

  shimmerFrameLayout.stopShimmer();
  shimmerFrameLayout.setVisibility(View.GONE);
  recyclerView.setVisibility(View.VISIBLE);
  ```

---

#### 5. 새로고침 기능

- **기능 설명**: 사용자가 화면을 아래로 끌어내리면 데이터를 다시 로드합니다.
- **핵심 구성요소**: `SwipeRefreshLayout`
- **관련 코드**:
  ```java
  swipeRefreshLayout.setOnRefreshListener(() -> {
      currentPage = 1;
      allItems.clear();
      currentQuery = null;
      fetchItemsFromServer("all");
      swipeRefreshLayout.setRefreshing(false);
  });
  ```

---

#### 6. 페이징 처리 (스크롤 시 추가 로딩)

- **기능 설명**: 리스트의 끝에 도달하면 다음 페이지 데이터를 자동으로 불러옵니다.
- **핵심 메서드**: `loadNextPage()`
- **관련 코드**:
  ```java
  recyclerView.addOnScrollListener(new RecyclerView.OnScrollListener() {
      @Override
      public void onScrolled(@NonNull RecyclerView recyclerView, int dx, int dy) {
          int lastVisibleItem = layoutManager.findLastVisibleItemPosition();
          int totalItemCount = layoutManager.getItemCount();

          if (!isLoading && totalItemCount <= (lastVisibleItem + 1)) {
              loadNextPage();
          }
      }
  });
  ```
