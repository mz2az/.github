<div align="center">

<img src="images/og-image.jpg" alt="SceneTrip" width="520">

# SceneTrip

K-드라마·영화 촬영지를 찾고, 여행 코스를 짜고, 여행 중 길을 안내받는 앱

[Repository](https://github.com/mz2az/SceneTrip)

</div>

<br>

| 개발 기간 | 개발 인원 | 소속 |
| :---: | :---: | :---: |
| 2026.06 – 2026.12 | 3명 | AI·SW마에스트로 17기 팀 mz2az |

## 목차

1. [소개](#소개)
2. [주요 화면](#주요-화면)
3. [기능](#기능)
4. [아키텍처](#아키텍처)
5. [ERD](#erd)
6. [기술 스택](#기술-스택)
7. [팀](#팀)

## 소개

K-드라마 촬영지 정보는 블로그와 지도 앱에 흩어져 있고 대부분 한국어로 되어 있습니다. 한국을 찾는 외국인 팬이 직접 모아서 동선을 짜기 어렵습니다.
SceneTrip은 작품을 고르면 촬영지를 지도에 보여 주고, 담은 장소로 며칠짜리 코스를 만들고, 여행 중에는 다음 장소까지 길을 안내합니다.

iOS 앱과 웹앱으로 서비스했고, 한국어·영어·일본어·중국어(번체)를 지원했습니다.
광고를 운영한 2026.11.02–11.25 동안 46개국에서 11,867명이 사용했습니다(GA4 활성 사용자). 서비스는 2026년 12월에 종료했습니다.

## 주요 화면

| 홈 | 작품으로 찾기 | 도시로 여행 짜기 | 내 지도 | 코스 편집 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="images/screen-home.jpg" width="160"> | <img src="images/screen-search.jpg" width="160"> | <img src="images/screen-city.jpg" width="160"> | <img src="images/screen-mymap.jpg" width="160"> | <img src="images/screen-course.jpg" width="160"> |
| 도시 고르기, 인기 작품, 오늘의 촬영지 | 작품의 촬영지를 지도와 목록으로 | 지도에 보이는 도시의 촬영지로 여행 시작 | 담은 장소와 주변 음식점·카페·숙소 | 날짜별 순서, 경로 최적화, 핀 추가 |

## 기능

- 작품·촬영지·배우 이름과 별칭 검색, 입력할 때마다 자동완성
- 지도에서 보이는 영역의 촬영지와 주변 음식점·카페·숙소 보기
- 담은 장소로 날짜별 코스 만들기, 끌어서 순서 바꾸기
- AI 여행 가이드와 대화하며 장소 추천과 코스 초안 받기
- 여행 중 다음 장소까지 대중교통·도보 길찾기, 방문 체크, 리뷰와 후기

가입 없이 바로 쓸 수 있고, 구글·애플로 로그인하면 그동안의 기록이 계정으로 옮겨집니다.

## 아키텍처

<p align="center"><img src="images/architecture.png" alt="SceneTrip AWS 아키텍처" width="900"></p>

## ERD

### 1. 작품 · 인물

<p align="center"><img src="images/erd-1.png" alt="ERD 1 - 작품·인물" width="100%"></p>

### 2. 촬영지 · 편의시설

<p align="center"><img src="images/erd-2.png" alt="ERD 2 - 촬영지·편의시설" width="100%"></p>

### 3. 계정

<p align="center"><img src="images/erd-3.png" alt="ERD 3 - 계정" width="100%"></p>

### 4. 찜 · 리뷰 · 코스

<p align="center"><img src="images/erd-4.png" alt="ERD 4 - 찜·리뷰·코스" width="100%"></p>

<sub>id 만 보이는 테이블은 다른 그림에 전체가 있는 같은 테이블입니다.</sub>

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white) ![OpenAPI](https://img.shields.io/badge/OpenAPI_3-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white) |
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat-square) ![pg_trgm](https://img.shields.io/badge/pg__trgm-336791?style=flat-square) |
| AI | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D?style=flat-square&logo=amazonaws&logoColor=white) |
| Client | ![Swift](https://img.shields.io/badge/SwiftUI-F05138?style=flat-square&logo=swift&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| Infra | ![EKS](https://img.shields.io/badge/EKS_Auto_Mode-FF9900?style=flat-square&logo=amazoneks&logoColor=white) ![RDS](https://img.shields.io/badge/RDS-527FFF?style=flat-square&logo=amazonrds&logoColor=white) ![S3](https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) |
| CI/CD · Build | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Bazel](https://img.shields.io/badge/Bazel-43A047?style=flat-square&logo=bazel&logoColor=white) |
| 관측 · 분석 | ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white) ![SigNoz](https://img.shields.io/badge/SigNoz-F25733?style=flat-square) ![Metabase](https://img.shields.io/badge/Metabase-509EE3?style=flat-square&logo=metabase&logoColor=white) ![GA4](https://img.shields.io/badge/GA4-E37400?style=flat-square&logo=googleanalytics&logoColor=white) |

## 팀

| 이름 | 역할 | 담당 |
| :---: | --- | --- |
| 정권호 | 백엔드·DB·인프라 | API 설계와 구현, 데이터 모델, AWS 구축과 운영 |
| 정승길 | 앱·웹 | iOS·웹 화면, 데이터 구축|
| 김태환 | 데이터·AI | 촬영지 데이터 구축, AI 여행 가이드 |

---

<sub>

이 성과는 2026년도 과학기술정보통신부의 재원으로 정보통신기획평가원의 지원을 받아 수행된 연구임. (IITP-2026-SW마에스트로과정)

This work was supported by the Institute of Information & Communications Technology Planning & Evaluation(IITP) grant funded by the Ministry of Science and ICT(MSIT) (IITP-2026-SW Maestro training course).

</sub>
