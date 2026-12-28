<div align="center">

<picture>
  <source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/header-narrow-dark.svg">
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/header-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/header-dark.svg">
  <img width="100%" alt="조성민 · Sungmin Jo — Software Engineer · Healthcare 5년+ · Backend · Full-stack · AWS · WeavrCare · Cloud EMR 닥터팔레트 2021.02 – 2026.06 · 맡은 영역: 예약 · 외부 연동 · 진료 · 진단 및 처방 · 수납 · AWS Infra · 비용 · 장애 · 성능" src="./assets/header-light.svg">
</picture>

<br><br>

WeavrCare의 Cloud EMR **닥터팔레트**를 Frontend로 시작해 Backend · AWS Infra까지, 5년 넘게 팀과 함께 만들었습니다.<br>
<sub>Software Engineer who built a cloud EMR with the team for 5+ years (2021–2026) — from Frontend to Backend and AWS Infra.</sub>

<a href="mailto:tjdals6695@gmail.com">tjdals6695@gmail.com</a>

</div>

## 한눈에

<picture>
  <source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/glance-narrow-dark.svg">
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/glance-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/glance-dark.svg">
  <img width="100%" alt="한눈에 — 5년+ Healthcare EMR (Frontend 2년 → Backend 3년) · 4 Channel 외부 예약을 한 Schedule로 (공통 연동 처리) · 42% Infra 비용 절감 (arm64 · 시간대 Auto Scaling) · Terraform — Console로 운영하던 Infra를 IaC로" src="./assets/glance-light.svg">
</picture>

<sub>제품 규모 · 닥터팔레트 사용 병의원 지금 600+곳 (공식 사이트 · 2026년 말 기준 · 회사 발표) — 팀이 함께 만든 제품 성과</sub>

## 맡은 일

<picture>
  <source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/work-narrow-dark.svg">
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/work-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/work-dark.svg">
  <img width="100%" alt="맡은 일 — 예약 · 외부 연동 2024.09–2026.06: 예약 Server(Planner), 네이버 예약 · 여신티켓 · Google 예약 · 병원 홈페이지를 공통 연동 처리로 묶음, Channel별 오류 Metric, 네이버 예약 시간 단위 고정 → 유연 단위 / 진료 · 진단 및 처방 · 수납 2023.04–2026.06: Order Set · Chart Template 새 Model, 진료비 계산 자동 회귀 검증, 팀과 함께한 진단 및 처방 v2 Refactoring · Migration에서 Domain Refactoring · Data Migration / AWS Infra · 비용 2024.03–2024.12: Console로 운영하던 ECS Service · VPC · Security Group을 Terraform Code로, 시간대 Auto Scaling, arm64 전환 — 각 항목 비용 기준 ECS 비용 −20% · Build Runner 비용 −38% / 장애 · 성능: Connection Pool Exhaustion → Sliding Window · RDS Proxy 적용, Thundering Herd → 배포 Pipeline Cache Warm-up 단계, 응답 40초 초과 병목 → Batch 조회, 대용량 CSV → 행 단위 Streaming" src="./assets/work-light.svg">
</picture>

<details>
<summary><img src="./assets/dot-rose.svg" width="10" height="10" alt=""> <b>장애 · 성능 문제는 이렇게 풀었습니다</b> — 증상 · 원인 → 해결</summary>
<br>

| 문제 | 원인 → 해결 |
| :-- | :-- |
| **Connection Pool Exhaustion**<br><sub>요청이 Connection을 얻지 못함</sub> | 대량 비동기 처리의 동시 연결이 DB Max Connection 초과<br>→ PromisePool Sliding Window → RDS Proxy 적용 · App Pool 상한 128 → 256 |
| **Thundering Herd**<br><sub>같은 조회가 DB로 몰림</sub> | 배포 직후 빈 Cache<br>→ 배포 Pipeline에 Cache Off → 만료 → Warm-up → On 단계 |
| **응답 40초 초과 병목**<br><sub>느린 응답</sub> | N+1 Query · 매 요청 전체 순회<br>→ Batch 조회 · Map 1회 구성 |
| **대용량 CSV 내보내기**<br><sub>OOM 위험 · 임시 파일 Leak</sub> | 전체 행 Memory 적재 뒤 변환<br>→ 행 단위 Streaming 쓰기 · 실패 시에도 임시 파일 삭제 |

</details>

<details>
<summary><img src="./assets/dot-violet.svg" width="10" height="10" alt=""> <b>Frontend · 개발 환경 · 개발 체계</b></summary>
<br>

| 영역 | 한 일 · 결과 |
| :-- | :-- |
| **Frontend**<br><sub>2021.02 – 2023.03</sub> | 진료 화면(Order Library · 수납 화면) · 검사 · Chart Template · Action Module<br>품질 CI(ESLint · Jest · GraphQL Schema Drift) · Design System |
| **Full-stack 겸임**<br><sub>2025.08 – 2026.06</sub> | 예약 연동 병원 홈페이지 · Monorepo Server + Web(2026.01 –) |
| **개발 환경**<br><sub>2024.04 – 2024.06</sub> | Branch마다 ECS Service · DB 격리 — Task 안 DB Container → 개발 RDS 안 전용 Database |
| **Observability**<br><sub>2023.04 – 2023.05</sub> | Web Datadog RUM · Session Replay 도입 · RUM ↔ APM Trace 연결 |
| **개발 체계 · AI 협업** | Server · Web Spec 문서(목표 · 비목표 · 정책) 체계를 팀과 공유 · UI · Pattern · Design System Guide 3종 · AI Coding Guide 규칙 보강 |

</details>

## 걸어온 길

<picture>
  <source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/timeline-narrow-dark.svg">
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/timeline-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HelloMandu/HelloMandu/HEAD/assets/timeline-dark.svg">
  <img width="100%" alt="걸어온 길 — 입사 전 2018.04–2020.12(디스이즈 Server 팀장 · 부산코딩경진대회 금상) · Frontend 2021.02–2023.03 · 진료 · 진단 및 처방 · 수납 2023.04–2026.06 · AWS Infra · 비용 2024.03–2024.12 · 예약 · 외부 연동 2024.09–2026.06 · Full-stack 겸임 2025.08–2026.06" src="./assets/timeline-light.svg">
</picture>

## Tech Stack

<sub>위 세 묶음은 운영에서 쓴 기술 · 마지막 묶음은 학습</sub>

<p>
<sub><b>Backend · Frontend</b></sub><br>
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white">
<img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white">
<img alt="TypeORM" src="https://img.shields.io/badge/TypeORM-FE0803?style=flat-square&logo=typeorm&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=20232A">
</p>

<p>
<sub><b>AWS · 운영</b></sub><br>
<img alt="AWS · ECS · RDS Proxy · Lambda" src="https://img.shields.io/badge/AWS-ECS%20%C2%B7%20RDS%20Proxy%20%C2%B7%20Lambda-37475A?style=flat-square&labelColor=232F3E">
<img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
<img alt="Datadog" src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white">
</p>

<p>
<sub><b>Data · AI 도구</b></sub><br>
<img alt="dbt" src="https://img.shields.io/badge/dbt-FF694B?style=flat-square">
<img alt="Dagster" src="https://img.shields.io/badge/Dagster-4F43DD?style=flat-square">
<img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white">
<img alt="Antigravity" src="https://img.shields.io/badge/Antigravity-5F6368?style=flat-square">
</p>

<p>
<sub><b>학습</b></sub><br>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
<img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white">
<img alt="MCP" src="https://img.shields.io/badge/MCP-2F363D?style=flat-square&logo=modelcontextprotocol&logoColor=white">
<img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
<img alt="JPA" src="https://img.shields.io/badge/JPA-59666C?style=flat-square">
</p>

<details>
<summary><img src="./assets/dot-gray.svg" width="10" height="10" alt=""> <b>자격 · 입사 전 활동</b></summary>
<br>

| 구분 | 내용 | 기간 |
| :-- | :-- | :-- |
| 자격 | AWS Certified Solutions Architect – Associate | 2024.05 |
| | 정보처리기사 | 2022.09 |
| 수상 | 2020 부산코딩경진대회 대학부 금상 | 2020.09 |
| | 제2회 동아대학교 학생 코딩경진대회 우수상 | 2020.12 |
| 외주 | 모두의 주차장 · 주차공유 Web App — React · Express · MySQL | 2020.11 – 2020.12 |
| 연구 | 학부연구생 · Computer Vision — YOLO 탐지 · SORT 추적 | 2019.03 – 2020.02 |
| 학교 App | 스마트캠퍼스 App '디스이즈(DSIS)' — 개발팀 부팀장 · Server 팀장 · Play Store · App Store 출시 | 2018.04 – 2020.09 |

</details>

<br>

<img width="100%" alt="" src="./assets/band.svg">

<div align="center">

**읽어 주셔서 감사합니다**

<a href="mailto:tjdals6695@gmail.com">tjdals6695@gmail.com</a>

<sub>포트폴리오 · 이력서 PDF는 메일로 요청해 주시면 보내 드립니다.<br>업무 Code는 회사 비공개 저장소에 있습니다.</sub>

</div>
