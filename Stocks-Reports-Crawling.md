#  📄 Stock Report Crawling
`Stock Report Crawling` 네이버 리포트에서 제공하는 `종목분석 리포트`에 대한 내용을 크롤링 한 것으로, 종목분석 리포트의 화면 구성에 맞춰서 크롤링을 진행하기 위한 코드입니다. `BeautifulSoup`을 사용하여 크롤링하였으며, 크롤링된 데이터는 `mongoDB`에 저장됩니다. 

---

## ✅ 주요 기능 요약

| 기능                         | 설명 |
|------------------------------|------|

![리포트 크롤링](https://github.com/user-attachments/assets/d1023a90-87f2-462c-98e1-83aa257be9a0)

---

## 🔧 주요 로직 설명

### 전체 리포트 크롤링 및 저장 - fetch_all_reports()