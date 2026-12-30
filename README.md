# 임재린 | Java / Spring 백엔드 개발자

[웹 포트폴리오](https://limjaelin.github.io/portfolio/) · [GitHub 프로필](https://github.com/LIMJAELIN)

2024년 2월부터 비즈비에서 인사·근태 ERP를 개발하고 있습니다. 근무계획 자동 생성, 그룹웨어·ESS 근태 API, 출퇴근 기록 수집과 재처리를 담당합니다.

## 주요 실무 사례

인사·근태 ERP는 Java 8, Spring Boot 2.3, MyBatis, Oracle을 사용합니다. 별도의 근태 수집 서버는 Java 17, Spring Boot 3.3.4, PostgreSQL을 사용하며 Windows 앱은 Electron, Node.js, SQLite로 장비 기록을 수집합니다.

| 사례 | 구현한 내용 |
| --- | --- |
| [월 근무계획 배치 재작성](https://limjaelin.github.io/portfolio/cases/monthly-work-plan/) | 당일치 생성에서 당월·익월 계획 자동 생성으로 전환했습니다. 교대근무를 추가하고 조회·채번·저장을 일괄 처리했습니다. |
| [그룹웨어·ESS 근태 API 25종](https://limjaelin.github.io/portfolio/cases/ess-attendance-api/) | 휴가·출장·연장근무 등의 신청·취소·조회 기능을 외부 화면과 연결했습니다. |
| [출퇴근 자동 수집과 누락 보정](https://limjaelin.github.io/portfolio/cases/attendance-automation/) | 정기 수집 및 일근태·전일 출퇴근 재집계, 소속이력 보정 배치를 개발했습니다. |
| [장비 기록 분할 전송과 분류 보정](https://limjaelin.github.io/portfolio/cases/attendance-integration/) | 100건씩 전송하고 완료된 기록의 상태를 보존하며, 재수신한 기록의 출퇴근 분류를 보정했습니다. |
| [근태 알림 재시도](https://limjaelin.github.io/portfolio/cases/notification-retry/) | 발송 대상을 선점하고 수신자별 결과와 재시도 대기시간을 반영했습니다. |
| [월 마감 후 정정](https://limjaelin.github.io/portfolio/cases/month-close-rebuild/) | 변경된 날짜를 보여 주고, 선택일 재집계와 월 합계 갱신을 한 트랜잭션으로 묶었습니다. |
| [일근태 재집계 API](https://limjaelin.github.io/portfolio/cases/batch-partial-failure/) | 사원과 근무일별로 트랜잭션을 분리하고 성공·건너뜀·실패를 집계했습니다. |
| [전자계약 연동](https://limjaelin.github.io/portfolio/cases/contract-callback/) | API 6종과 계약 생성·상태 조회·서명 완료 및 반려 콜백을 연동했습니다. |

[다른 실무 사례](https://limjaelin.github.io/portfolio/#projects)와 [월 마감, 일근태 재집계와 자동 배치의 차이](case-studies/erp-batch.md)도 정리했습니다.

## 팀 프로젝트

[주식 데이터 수집 서비스와 웹 대시보드](https://limjaelin.github.io/portfolio/cases/market-dashboard/)의 웹 대시보드 전체와 히트맵 생성을 제외한 데이터 수집을 담당했습니다. 복합 커서, 이전 요청 취소와 지연 응답 처리, 시세 조회 실패 시 기존 값 사용 여부 판단을 구현했습니다.

## 개인 프로젝트

- **StratDock Observatory**: 원본 서비스의 [JPA 검토 이력 API](https://limjaelin.github.io/portfolio/cases/observatory-review-api/)에 PostgreSQL 고유 제약을 적용해 동일한 동시 요청의 중복 저장을 방지했습니다. 원본과 분리한 [읽기 전용 공개 데모](https://github.com/LIMJAELIN/StratDock-Observatory-demo)는 합성 데이터로 동작합니다.
- **Stock-manager**: AWS에 배포한 개인 프로젝트에서 [ECS 기동 실패와 PostgreSQL 잠금 대응](case-studies/stock-manager.md), [과거 시점 데이터 검증](https://limjaelin.github.io/portfolio/cases/stock-manager-logic/)을 정리했습니다.
