<h1 align="center">안녕하세요, 박성열입니다.</h1>

<p align="center"><b>Backend × Data, end to end.</b></p>

<p align="center">
<b>원천 데이터 수집부터 API와 사용자 화면까지</b> 설계하는 백엔드·데이터 엔지니어입니다.<br/>
병의원 영업 플랫폼의 조회 성능과 데이터 품질을 개선하고 AI가 제시한 답변의 근거를 추적하는 서비스를 개발했습니다.
</p>

<p align="center">
  <a href="https://suungyul.github.io/suungyul/"><img src="https://img.shields.io/badge/Portfolio-0FA968?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:pmtf00@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### About Me

- GC(녹십자홀딩스) 2025.04 – 2026.12. 모바일 앱 개발로 합류했으며, 기획 요구사항의 기술 설계부터 웹·앱 프론트엔드와 백엔드·데이터·인프라 개발·배포·운영까지 전담했습니다.
- 개발 1명(본인)·PM 1명·디자인 1명으로 병원 약 8만 곳·진단검사 1,310만 행을 다루는 제품을 개발·운영했습니다. 탁은 2026.10 운영 종료·아카이브했으며 의원급 의료진 수집기를 개발하고 레퍼런 포털의 사내 배포와 전달을 마쳤습니다.
- 구조가 없던 FastAPI 서버와 불안정한 데이터 배치를 레이어드 아키텍처와 Airflow 기반으로 재구축했습니다.
- 아키텍처와 우선순위는 직접 판단하고, Claude·Codex는 구현과 검증을 가속하는 도구로 활용합니다.
- 연락: **pmtf00@gmail.com**

### What I've Built

- **[문서 기반 의사결정 지원](https://suungyul.github.io/suungyul/#decision-evidence) · 사내 AI 해커톤 팀 3위** — pgvector 검색과 Neo4j 지식 그래프를 연결하고, 답변에서 인용된 문서 버전과 원문을 찾아갈 수 있는 기능 구현
- **자연어 검색** — 후속 질문에서 유지할 필터를 구분하고 목록과 지도에 표시한 결과를 별도 SQL 조회 결과와 대조
- **변동 알림** — 관측 이력과 사건을 분리해 동일 자료를 재처리할 때 중복 알림 방지
- **백엔드 성능 엔지니어링** — 약 8만 병원의 데이터를 제공하는 CRM에서 인수한 레거시 API 최대 6분 → 개선 후 0.2초, 병원 상세 조회 92초 → 0.3초
- **병원 고객군·추가 제안 목록** — 등록 사용자 26명의 프리오픈 서비스에서 거래의 최근성·빈도·금액으로 병원 고객군을 나누고, 함께 팔리는 제품을 캠페인 조건으로 연결
- **진단검사 사업부 확장** — 매출 데이터가 없는 사업부에 검사 건수 기준을 적용하고 1,310만 행의 월별 증분 적재 구성
- **병원 업로드 매칭** — 병원 마스터 8만 건·62행 업로드 기준 150초 → 7초, NDJSON 스트리밍 진행률, PII 스캔·차단 적용
- **병원 CRM 데이터 정합성 개선** — 행정구역 개편에 따른 코드 연결 단절을 보정해 누락 병원 약 1,900건 복구
- **개원예정 탐지 파이프라인** — 2026.07 자체 수집 전환. 채용 OCR·맥락 판정과 규칙 추출을 분리하고 머니핀 사업자등록 병합·체크포인트·2단 워치독 운영. 병원특성 추출률 8%→88%(업체 911건·자체 315건, 기간별 표본 비교)
- **레퍼런 고객 포털** — Java/Spring Boot·MSSQL·Vue로 구현해 사내 배포·전달 완료. 무필터 의사 목록 API 368ms→21ms, 단위·통합·E2E 테스트
- **의원급 의료진 수집기** — 공식 근거·지점·OCR 충돌 검증, 실행·브라우저 장애 재현, 불변 결과·복구·외부 적재 확인. 장애 재현·회귀 테스트로 정상 결과 보존
- **꾹 데이터 배치** — 약 3,700명 규모의 서비스 데이터 기반. Airflow DAG 9개·태스크 격리, 161개 테이블 개발 미러, 이벤트 멱등 적재·지연 수집, 원천 행수 급감 차단
- **장애 원인 분석과 복구** — 시스템 커밋·핸들 분석으로 호스트 메모리 누수 특정. Snowflake 로그인 오류·인증 정책 대조 후 키페어 전환, 전날 매핑 폴백으로 하류 배치 보호
- **AI 협업 타깃 추천** — 소개서 분석·조건 추천을 Bedrock 구조화 출력으로 연동하고 병원 추출·담당자 배정은 규칙·SQL로 분리. 승인·예약 발송·Flutter 방문추천까지 구현해 개발 환경 배포. 개발 타깃 조회 1.3초→0.06초, 승인 시 발송 대상 9,000개 병원 저장 50초→0.5초
- **개발 플랫폼 이전** — GitLab 이관 전후의 기본 브랜치 커밋과 작업 이력 대조, 배포 검증과 운영 문서 작성
- **데이터 품질** — 배치 전후의 인덱스 일관성을 점검하고, 데이터 복제 중 NULL이 변환되는 원인을 바로잡아 원본과 대조
- **앱·API 성능 개선** — 지도 이동 중 건수 조회와 목록 요청 분리. 로컬 개발 동일 이동 10회 1.48초·90KB→0.50초·0.8KB

### AI 활용

면접관으로서 답변을 기억하며 질문과 평가를 동시에 준비해야 하는 불편을 직접 느꼈습니다. 음성인식·후속 질문 추천·평가 초안을 연결한 작은 보조 도구를 자발적으로 만들어 실제 면접에 활용했습니다. 일상 업무에서 AI 적용 지점을 찾고 필요한 도구로 구현하며, 최종 판단은 직접 합니다.

### Representative Decision

- **문제 정의** — 병원 마스터 8만 건과 62행 업로드를 비교하는 데 150초가 걸려 60초 게이트웨이 제한을 넘었고, 사용자는 정상 처리 중인 작업도 실패로 인식했습니다.
- **의사결정** — 타임아웃만 늘리지 않고 ID 인덱스·지역 선분할로 매칭 비용을 먼저 줄인 뒤, NDJSON 스트리밍으로 실제 진행률을 전달했습니다.
- **결과** — 자동매핑을 150초 → 7초(62행 기준)로 단축하고, 더 긴 작업도 진행 상태를 확인하며 완료할 수 있게 했습니다.
- **트레이드오프** — 프론트 스트림 파싱과 미들웨어 처리가 복잡해지는 대신, 스트리밍 응답에만 압축을 우회하고 기존 동기 API를 fallback으로 유지해 변경 범위를 제한했습니다.

### Tech Stack

**AI · Search**

RAG · PostgreSQL/pgvector · Neo4j/Cypher · ONNX Runtime · LiteLLM · AWS Bedrock

**Data Engineering**

![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

검증: pytest · JUnit · Vitest · Playwright · 동일 입력 모델 비교 · 장애 재현

**Data Analysis**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Infra / DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Product Clients**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

### Certifications & Awards

- 사내 AI 해커톤 팀 3위 · 문서 기반 의사결정 지원 (2026)
- 정보처리기사 · SQLD (2024)
- 캡스톤디자인 경진대회 금상 (2024) · 육군 참모총장 표창 (사이버, 2021)

### GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=SuungYul&show_icons=true&hide_border=true&theme=vue" alt="stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SuungYul&layout=compact&hide_border=true&theme=vue" alt="top languages"/>
</p>
