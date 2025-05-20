# 요구사항 문서화

## 요구사항 정의서

- 프로젝트의 목표와 범위를 정의하고 백엔드,프론트엔드, 디자이너, 이해관계자들 간의 의사소통 도구로 활용
- 다양한 사용자 니즈 반영한 기능 및 인터페이스 정의  
  ![요구사항 정의서](https://github.com/user-attachments/assets/d40f57c3-e5ad-48ca-bf76-6a735bc2a48f)


## 메뉴 구조도

- 애플리케이션의 네이게이션 구조를 시각적으로 표현 
- 메인화면, 상세화면, 검색화면, 추천화면 구성  
  ![메뉴 구조도](https://github.com/user-attachments/assets/ae334544-bde7-4b51-b090-2eb35b6ab4e0)


## 시퀀스 다이어그램

- 객체 간의 상호작용을 나타내는 UML(Unified Modeling Language) 다이어그램 중 하나
- 시간의 흐름에 따른 객체 간의 메시지 교환을 보여주는데 사용


- 로그인 및 추천 
  ![로그인 및 추천](https://github.com/user-attachments/assets/e2aa0527-2750-46d6-b0e4-133419aa7f99)


- 리포트 크롤링  
  ![리포트 크롤링](https://github.com/user-attachments/assets/8ac60a66-cc82-44c8-add3-9a8be9008cf4)

- 검색  
  ![검색](https://github.com/user-attachments/assets/35e2cc84-1ad5-47a6-b29f-07f96a8a68a8)

- 키워드 추출  
  ![키워드 추출](https://github.com/user-attachments/assets/f6285aaf-53e6-49b9-8ab2-20b08c802a99)

- 플레이리스트 기능  
  ![플레이리스트 기능1](https://github.com/user-attachments/assets/1096cea0-f116-4a6b-a12f-350e6109303a) 
  ![플레이리스트 기능2](https://github.com/user-attachments/assets/9cee8b8b-e5d1-4c31-a3ba-a64da9c3dd35)

- 오디오 재생 (TTS)  
  ![오디오 재생](https://github.com/user-attachments/assets/1e46fe4b-2b07-4a78-8591-755993181da9)


## 시스템 구성도

- 시스템의 전체 구조를 시각적으로 표현
- 시스템의 다양한 구성 요소와 이를 간의 상호작용을 보여줌으로써 시스템의 설계와 이해를 도움

- Android App → Django 서버 (Azure VM, Docker Compose 배포) → MongoDB  
- GitHub Actions + GitHub Runner를 통한 CI/CD 구성  
  ![시스템 구성도](https://github.com/user-attachments/assets/067d1881-415a-4f9e-b523-bf0e186619da)


## 프로토타입

- 시제품이 나오기 전의 제품 디자인의 원형으로 개발을 검증하고 오류를 피드백을 통해 개선

- 버전별 주요 기능 및 UI 개선 이력  
  ![프로토타입](https://github.com/user-attachments/assets/b0adafd1-980f-4c73-89d6-51ee00127688)


## 형상관리

- 소스코드, 구성 파일 등을 효율적으로 관리하고 변경 사항을 추적
- 팀 간의 협업을 용이하게 하기 위한 계획을 포함
- GitHub, Docker, CI/CD 구축  
- 추후 ELK 스택 도입 예정
-
