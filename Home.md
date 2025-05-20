<html>
<body>
<!--StartFragment--><h1 data-start="129" data-end="157" class="">📚 TalkStock - GitHub Wiki</h1>
<h2 data-start="159" data-end="164" class="">목차</h2>
<ul data-start="165" data-end="252">
<li data-start="165" data-end="186" class="">
<p data-start="167" data-end="186" class=""><a data-start="167" data-end="186" class="" rel="noopener" href="#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94">프로젝트 개요</a></p>
</li>
<li data-start="187" data-end="210" class="">
<p data-start="189" data-end="210" class=""><a data-start="189" data-end="210" class="" rel="noopener" href="#%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EB%AC%B8%EC%84%9C%ED%99%94">요구사항 문서화</a></p>
- [요구사항 문서화](Requirements Document)
</li>
<li data-start="211" data-end="236" class="">
<p data-start="213" data-end="236" class=""><a data-start="213" data-end="236" class="" rel="noopener" href="#%ED%8C%8C%ED%8A%B8%EB%B3%84-%EC%A7%84%ED%96%89-%EC%83%81%ED%99%A9">파트별 진행 상황</a></p>
</li>
<li data-start="237" data-end="252" class="">
<p data-start="239" data-end="252" class=""><a data-start="239" data-end="252" class="" rel="noopener" href="#%ED%8C%80-%EC%86%8C%EA%B0%9C">팀 소개</a></p>
</li>
</ul>
<hr data-start="254" data-end="257" class="">
<h2 data-start="259" data-end="269" class="">프로젝트 개요</h2>
<h3 data-start="271" data-end="287" class="">비즈니스 요구사항 파악</h3>
<ul data-start="288" data-end="391">
<li data-start="288" data-end="326" class="">
<p data-start="290" data-end="326" class="">이동 중 핸드폰 사용이 어려운 상황에서도 증권 정보를 손쉽게 접근</p>
</li>
<li data-start="327" data-end="361" class="">
<p data-start="329" data-end="361" class="">증권 리포트 요약 + TTS 기능을 통한 핸즈프리 앱 개발</p>
</li>
<li data-start="362" data-end="391" class="">
<p data-start="364" data-end="391" class="">초심자도 이해하기 쉽게 핵심 정리 및 편의성 강화</p>
</li>
</ul>
<h3 data-start="393" data-end="408" class="">기대효과 및 활용분야</h3>
<ul data-start="409" data-end="466">
<li data-start="409" data-end="425" class="">
<p data-start="411" data-end="425" class="">증권 리포트 진입장벽 낮춤</p>
</li>
<li data-start="426" data-end="451" class="">
<p data-start="428" data-end="451" class="">리포트 소비 시간 단축 및 멀티태스킹 지원</p>
</li>
<li data-start="452" data-end="466" class="">
<p data-start="454" data-end="466" class="">투자 정보 접근성 혁신</p>
</li>
</ul>
<h3 data-start="468" data-end="483" class="">사용자 요구사항 정의</h3>
<ul data-start="484" data-end="585">
<li data-start="484" data-end="510" class="">
<p data-start="486" data-end="510" class="">리포트 목록 표시 (RecyclerView)</p>
</li>
<li data-start="511" data-end="534" class="">
<p data-start="513" data-end="534" class="">상세 리포트 보기 및 원본 PDF 제공</p>
</li>
<li data-start="535" data-end="557" class="">
<p data-start="537" data-end="557" class="">Google TTS를 통한 음성 출력</p>
</li>
<li data-start="558" data-end="569" class="">
<p data-start="560" data-end="569" class="">플레이리스트 기능</p>
</li>
<li data-start="570" data-end="585" class="">
<p data-start="572" data-end="585" class="">검색 및 추천 기능 제공</p>
</li>
</ul>
<hr data-start="587" data-end="590" class="">
<h2 data-start="592" data-end="603" class="">요구사항 문서화</h2>
<h3 data-start="605" data-end="617" class="">요구사항 정의서</h3>
<ul data-start="618" data-end="648">
<li data-start="618" data-end="648" class="">
<p data-start="620" data-end="648" class="">다양한 사용자 니즈 반영한 기능 및 인터페이스 정의</p>
<img width="452" alt="image" src="https://github.com/user-attachments/assets/d40f57c3-e5ad-48ca-bf76-6a735bc2a48f" />

</li>
</ul>
<h3 data-start="650" data-end="660" class="">메뉴 구조도</h3>
<img width="279" alt="image" src="https://github.com/user-attachments/assets/ae334544-bde7-4b51-b090-2eb35b6ab4e0" />

<ul data-start="661" data-end="688">
<li data-start="661" data-end="688" class="">
<p data-start="663" data-end="688" class="">메인화면, 상세화면, 검색화면, 추천화면 구성</p>
</li>
</ul>

<h3 data-start="750" data-end="763" class="">시퀀스 다이어그램</h3>
<ul data-start="764" data-end="825">
<li data-start="764" data-end="774" class="">
<p data-start="766" data-end="774" class="">로그인 및 추천</p>
<img width="383" alt="image" src="https://github.com/user-attachments/assets/6a8afaa9-ec07-4dd8-b424-1e23f0f6f99f" />

</li>
<li data-start="775" data-end="784" class="">
<p data-start="777" data-end="784" class="">리포트 크롤링</p>
<img width="388" alt="image" src="https://github.com/user-attachments/assets/8ac60a66-cc82-44c8-add3-9a8be9008cf4" />

</li>
<li data-start="785" data-end="789" class="">
<p data-start="787" data-end="789" class="">검색</p>
<img width="421" alt="image" src="https://github.com/user-attachments/assets/35e2cc84-1ad5-47a6-b29f-07f96a8a68a8" />

</li>
<li data-start="790" data-end="798" class="">
<p data-start="792" data-end="798" class="">키워드 추출</p>
<img width="393" alt="image" src="https://github.com/user-attachments/assets/f6285aaf-53e6-49b9-8ab2-20b08c802a99" />

</li>
<li data-start="799" data-end="810" class="">
<p data-start="801" data-end="810" class="">플레이리스트 기능</p>
<img width="395" alt="image" src="https://github.com/user-attachments/assets/1096cea0-f116-4a6b-a12f-350e6109303a" />
<img width="404" alt="image" src="https://github.com/user-attachments/assets/9cee8b8b-e5d1-4c31-a3ba-a64da9c3dd35" />


</li>
<li data-start="811" data-end="825" class="">
<p data-start="813" data-end="825" class="">오디오 재생 (TTS)</p>
<img width="460" alt="image" src="https://github.com/user-attachments/assets/1e46fe4b-2b07-4a78-8591-755993181da9" />

</li>
</ul>

<h3 data-start="993" data-end="1004" class="">시스템 구성도</h3>
<img width="281" alt="image" src="https://github.com/user-attachments/assets/067d1881-415a-4f9e-b523-bf0e186619da" />

<ul data-start="1005" data-end="1116">
<li data-start="1005" data-end="1070" class="">
<p data-start="1007" data-end="1070" class="">Android App → Django 서버 (Azure VM, Docker Compose 배포) → MongoDB</p>
</li>
<li data-start="1071" data-end="1116" class="">
<p data-start="1073" data-end="1116" class="">GitHub Actions + GitHub Runner를 통한 CI/CD 구성</p>
</li>
</ul>
<h3 data-start="1118" data-end="1127" class="">프로토타입</h3>
<img width="452" alt="image" src="https://github.com/user-attachments/assets/b0adafd1-980f-4c73-89d6-51ee00127688" />

<ul data-start="1128" data-end="1150">
<li data-start="1128" data-end="1150" class="">
<p data-start="1130" data-end="1150" class="">버전별 주요 기능 및 UI 개선 이력</p>
</li>
</ul>
<h3 data-start="1152" data-end="1160" class="">형상관리</h3>
<ul data-start="1161" data-end="1205">
<li data-start="1161" data-end="1187" class="">
<p data-start="1163" data-end="1187" class="">GitHub, Docker, CI/CD 구축</p>
</li>
<li data-start="1188" data-end="1205" class="">
<p data-start="1190" data-end="1205" class="">추후 ELK 스택 도입 예정</p>
</li>
</ul>
<hr data-start="1207" data-end="1210" class="">
<h2 data-start="1212" data-end="1224" class="">파트별 진행 상황</h2>
<h3 data-start="1226" data-end="1250" class="">Front-end (김석영, 이재용)</h3>
<ul data-start="1251" data-end="1333">
<li data-start="1251" data-end="1280" class="">
<p data-start="1253" data-end="1280" class="">초기 UI 프로토타입 → UI 개선 및 기능 추가</p>
</li>
<li data-start="1281" data-end="1304" class="">
<p data-start="1283" data-end="1304" class="">TTS 기반 mp3 저장 및 재생 기능</p>
</li>
<li data-start="1305" data-end="1321" class="">
<p data-start="1307" data-end="1321" class="">오디오 이어듣기 기능 구현</p>
</li>
<li data-start="1322" data-end="1333" class="">
<p data-start="1324" data-end="1333" class="">검색 기능 활성화</p>
</li>
</ul>
<h3 data-start="1335" data-end="1358" class="">Back-end (조선현, 유안식)</h3>
<ul data-start="1359" data-end="1466">
<li data-start="1359" data-end="1372" class="">
<p data-start="1361" data-end="1372" class="">네이버 리포트 크롤링</p>
</li>
<li data-start="1373" data-end="1398" class="">
<p data-start="1375" data-end="1398" class="">리포트 요약 (GPT-4o-mini 사용)</p>
</li>
<li data-start="1399" data-end="1433" class="">
<p data-start="1401" data-end="1433" class="">키워드 추출 (TF-IDF, KRWordRank 등 비교)</p>
</li>
<li data-start="1434" data-end="1466" class="">
<p data-start="1436" data-end="1466" class="">추천 알고리즘 구현 (등락률 및 인기 검색 종목 기반)</p>
</li>
</ul>
<h3 data-start="1468" data-end="1493" class="">Infra &amp; PM (이재용, 조선현)</h3>
<ul data-start="1494" data-end="1581">
<li data-start="1494" data-end="1510" class="">
<p data-start="1496" data-end="1510" class="">Azure VM 환경 구축</p>
</li>
<li data-start="1511" data-end="1553" class="">
<p data-start="1513" data-end="1553" class="">GitHub Actions + GitHub Runner를 통한 자동 배포</p>
</li>
<li data-start="1554" data-end="1581" class="">
<p data-start="1556" data-end="1581" class="">프로젝트 전반 관리, 주간 회의, 문서화 진행</p>
</li>
</ul>
<hr data-start="1583" data-end="1586" class="">
<h2 data-start="1588" data-end="1595" class="">팀 소개</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
<img width="702" alt="image" src="https://github.com/user-attachments/assets/82c11b92-df58-4074-9aa7-f88d42f19bdb" />
</div></div><!--EndFragment-->
</body>
</html>📚 TalkStock - GitHub Wiki




