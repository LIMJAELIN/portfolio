# 임재린 | Java / Spring 백엔드 개발자

[웹 포트폴리오](https://limjaelin.github.io/portfolio/) · [GitHub 프로필](https://github.com/LIMJAELIN)

2024년 2월부터 비즈비에서 인사·근태 ERP를 개발하고 있습니다. 출퇴근 기록 수집부터 월 마감까지, 같은 기록을 다시 처리할 때 무엇을 유지하고 어떤 값을 갱신할지 업무에 맞게 구현했습니다.

## 회사에서 개발한 기능

인사·근태 ERP는 Java 8, Spring Boot 2.3, MyBatis, Oracle을 사용합니다. 별도의 근태 수집 서버는 Java 17, Spring Boot 3.3.4, PostgreSQL을 사용하며 Windows 앱은 Electron, Node.js, SQLite로 장비 기록을 수집합니다.

| 사례 | 구현한 내용 |
| --- | --- |
| [월 마감 후 정정](https://limjaelin.github.io/portfolio/cases/month-close-rebuild/) | 변경된 날짜를 찾아 담당자에게 보여 주고, 선택일 재집계와 월 합계 갱신을 한 트랜잭션으로 묶었습니다. |
| [장비 기록 재전송과 분류 보정](https://limjaelin.github.io/portfolio/cases/attendance-integration/) | 한 장비의 전송 완료 상태를 보존하고, 수집 서버에 다시 들어온 기록은 새 분류가 명확하고 기존 값과 다를 때만 고쳤습니다. |
| [전자계약 연동](https://limjaelin.github.io/portfolio/cases/contract-callback/) | API 6종을 연동하고 완료와 반려 콜백의 필수값, 상태를 갱신할 계약을 확인했습니다. |
| [일근태 재집계 API](https://limjaelin.github.io/portfolio/cases/batch-partial-failure/) | 사원과 근무일별로 트랜잭션을 분리하고 성공, 건너뜀, 실패를 따로 집계했습니다. |
| [근태 알림 재시도](https://limjaelin.github.io/portfolio/cases/notification-retry/) | 조건부 갱신으로 발송 대상을 선점하고 수신자별 결과와 재시도 대기시간을 반영했습니다. |
| [과거 기록 수집](https://limjaelin.github.io/portfolio/cases/attendance-history/) | 7일 단위로 수집하는 비동기 작업에서 취소 요청과 실제 중단을 구분했습니다. |

[월 마감, 일근태 재집계와 자동 배치의 차이](case-studies/erp-batch.md)도 정리했습니다. 다른 실무 사례는 [근무일 기준의 연속 휴가 계산](https://limjaelin.github.io/portfolio/cases/workday-periods/), [교대근무와 휴게시간](https://limjaelin.github.io/portfolio/cases/work-schedule-policy/), [기존 다중 DB 환경에서 관계사 조회](https://limjaelin.github.io/portfolio/cases/multi-datasource-routing/), [사원등록 화면의 지연 로딩](https://limjaelin.github.io/portfolio/cases/employee-loading-performance/)에서 볼 수 있습니다.

## 팀 프로젝트

[주식 데이터 수집 서비스와 웹 대시보드](https://limjaelin.github.io/portfolio/cases/market-dashboard/)에서 웹 전체를 개발했습니다. 데이터 수집은 히트맵 생성을 제외하고 모두 담당했습니다. 리포트 목록은 날짜, 생성 시각, ID를 묶은 커서로 조회하고, 시세 수집에 실패하면 마지막 성공 시각과 거래 세션을 확인해 기존 값의 사용 가능 여부를 판단했습니다.

## 개인 프로젝트

- **StratDock Observatory**에서 읽기 전용 DB 연결을 분리하고 PostgreSQL의 합성 데이터가 Spring API를 거쳐 React 화면에 표시되는 과정을 테스트했습니다. [합성 데이터로 실행하는 공개 데모 코드](https://github.com/LIMJAELIN/StratDock-Observatory-demo)를 볼 수 있습니다.
- **Stock-manager**는 AWS에 배포했던 이전 개인 프로젝트입니다. [ECS 기동 실패와 PostgreSQL 잠금 대응](case-studies/stock-manager.md), [과거 시점 데이터 검증](https://limjaelin.github.io/portfolio/cases/stock-manager-logic/)을 정리했습니다.
