# 임재린 | Java / Spring Backend Developer

**포트폴리오:** [웹사이트 보기](https://limjaelin.github.io/portfolio/)

2024년 2월부터 Java 8/Spring Boot·MyBatis·Oracle 기반 인사·근태·급여 ERP의 백엔드와 업무 화면을 개발했습니다. 근무정책·마감/재집계·다중 DB 라우팅·배치 트랜잭션·외부 시스템 연동을 다루었고, 별도 Windows 근태 수집 앱(Electron/Node.js)의 외부 DB·시간대 처리도 개발·수정했습니다.

개인 프로젝트에서는 AWS ECS/Fargate·PostgreSQL 배포 및 장애 대응을 경험했고, 현재는 StratDock(연구·검증)과 별도 Java/Spring 관제 앱인 StratDock-Observatory를 개발하고 있습니다.

## 회사 업무

| 사례 | 문제·개발 기여 | 상세 |
|---|---|---|
| **월근태 마감 변경 감지와 선택 재집계** | 마감 후 4종 원천 변경 시각 비교, 확인 기록, 잠금·선택 재집계 | [상세 페이지](https://limjaelin.github.io/portfolio/cases/month-close-rebuild/) |
| **Windows 근태 데이터 수집·연동** | PostgreSQL/SQLite 동기화, KST/UTC 변환, ODBC 진단, CALS↔ERP 데이터 계약 | [상세 페이지](https://limjaelin.github.io/portfolio/cases/attendance-integration/) |
| **근무정책 기반 계획 생성** | 5개 근무유형·3개 휴게시간 소스, 익일·휴일·퇴직일·수동 수정 보호 | [상세 페이지](https://limjaelin.github.io/portfolio/cases/work-schedule-policy/) |
| **Multi DataSource Routing** | 회사 코드 기준 3개 DB 환경, `LazyConnectionDataSourceProxy` / HikariCP | [상세 페이지](https://limjaelin.github.io/portfolio/cases/multi-datasource-routing/) |
| **배치 부분 실패 격리·재처리** | 처리 단위별 `REQUIRES_NEW`, 성공/실패 집계, 재처리 누락 조건 수정 | [상세 페이지](https://limjaelin.github.io/portfolio/cases/batch-partial-failure/) |
| **사원등록 초기 로딩 분석·개선** | 화면·API 호출 경로 분석과 지연 로딩 | [상세 페이지](https://limjaelin.github.io/portfolio/cases/employee-loading-performance/) |

그 외 전자계약 REST API 6종의 요청·외부 ID 매핑·상태/PDF 조회, 근무계획 변경 후 DB 재계산 연계, 조건검색 API 등 기능 개발 경험이 있습니다.

**주요 기술:** Java 8, Spring Boot 2.3.1, Spring MVC, Spring Transaction, MyBatis, Oracle, HikariCP, Spring Scheduler, REST API, AngularJS

## 개인 프로젝트

### StratDock — 현재 개발·검증

Python·PostgreSQL·QuantConnect로 투자 데이터를 수집하고, 데이터 출처와 기준 시점을 점검하는 연구 도구를 개발하고 있습니다.

### StratDock-Observatory — 개인 Java/Spring 관제 앱

Java·Spring Boot·PostgreSQL·React로 실행 이력과 상태를 조회하는 화면과 API를 개발했습니다.

### Stock-manager — 이전 프로젝트 / 레거시 참고용

투자 데이터 수집·처리 프로젝트입니다. AWS ECS/Fargate와 RDS에 배포하고, AWS 콘솔에서 환경을 설정했습니다.

- Docker·PostgreSQL → AWS ECS/Fargate·ECR·RDS 배포 및 GitHub Actions CI/CD
- ECS Task 기동 실패 분석, PostgreSQL deadlock·lock timeout 대응
- [클라우드 운영 사례](https://limjaelin.github.io/portfolio/cases/stock-manager-production/)
- [시간 데이터·전략 평가 검증](https://limjaelin.github.io/portfolio/cases/stock-manager-logic/)

### StockDataController — 팀 프로젝트

Python/FastAPI·PostgreSQL 기반 데이터 수집 프로젝트에서 외부 API 호출 제한, 거래 시간 처리, 수집 오류와 뉴스 처리 흐름을 다뤘습니다.

### Backend Engineering Lab — Java 학습 저장소

Java 21·Spring Boot 4·Spring Data JPA·Hibernate·PostgreSQL로 영속성 컨텍스트, Dirty Checking, N+1/Fetch Join, 낙관적 락, 트랜잭션 전파를 작은 테스트로 재현했습니다.

[→ backend-engineering-lab](https://github.com/LIMJAELIN/backend-engineering-lab)

## 링크

- [Portfolio Website](https://limjaelin.github.io/portfolio/)
- [GitHub Profile](https://github.com/LIMJAELIN)
- [Backend Engineering Lab](https://github.com/LIMJAELIN/backend-engineering-lab)
