# CS 스터디 커리큘럼

W01–W08은 공통 주차입니다. 전원이 각 주차의 필수(Core) 개념을 학습합니다. 개인 심화(Extra)는 원하는 사람만 자유롭게 공부합니다. W09 정보보안은 주차 전체가 선택입니다.

| 주차 | 주제 | 참여 | 학습 방향 |
|---|---|---|---|
| [W01](CS-W01-architecture.md) | 컴퓨터구조 — CPU·메모리·데이터 표현 | 공통 | 명령어 실행과 메모리 계층 |
| [W02](CS-W02-os-process-concurrency.md) | 운영체제 I — 프로세스·스레드·동시성 | 공통 | 스케줄링과 동기화 |
| [W03](CS-W03-os-memory-io.md) | 운영체제 II — 가상 메모리·파일·I/O | 공통 | 메모리 관리와 입출력 |
| [W04](CS-W04-os-pintos.md) | 운영체제 III — Pintos 과제 복습 | 공통 | Pintos에서 W02–W03 개념 복습 |
| [W05](CS-W05-database-storage-query.md) | 데이터베이스 I — 모델링·저장 구조·쿼리 성능 | 공통 | 데이터 모델링과 인덱스 |
| [W06](CS-W06-database-transaction-recovery.md) | 데이터베이스 II — 트랜잭션·동시성·복구 | 공통 | 트랜잭션 격리와 장애 복구 |
| [W07](CS-W07-network-transport.md) | 네트워크 I — 계층·IP·TCP/UDP | 공통 | 계층별 전달과 TCP 연결 |
| [W08](CS-W08-network-web-infra.md) | 네트워크 II — HTTP·웹 통신·서비스 인프라 | 공통 | 웹 요청 흐름과 누적 질문 복습 |
| [W09](CS-W09-security.md) | 정보보안 — 암호·인증·웹 보안 | 선택 | 정보보안 기초 |

## 학습·면접 기준

- 필수 개념은 정의, 동작 원리, 관련 개념과의 차이, 적용 상황을 자신의 말로 설명할 수 있을 때까지 학습한다. 공부하면서 함께 물어볼 질문을 준비한다.
- W04에는 W02–W03에 학습한 운영체제 개념을 실제 Pintos 과제에서 다시 확인한다. W08에는 네트워크 개념과 함께 앞 주차에서 답하기 어려웠던 질문도 복습한다.
- 선택으로 학교 과제나 개인 프로젝트 경험을 연결할 수 있다. 예를 들어 DB 주차에는 API를 구현하며 어디까지를 한 트랜잭션으로 묶을지 고민한 이유를 정리할 수 있다. 실제 관찰과 가설을 구분하고 공유할 권한이 있는 자료만 사용한다.
- 학습 자료의 형식과 모의면접 진행 방식은 [스터디 운영 규칙](../CONTRIBUTING.md)을 따른다.

## 네트워크 미수강자 브릿지 (선택)

W05–W06에 네트워크 기초를 먼저 보고 싶은 사람은 IP·MAC·포트, 계층·캡슐화, TCP·UDP, DNS·HTTP 요청 흐름을 살펴볼 수 있다. [한양대 컴퓨터네트워크 강의](https://www.kocw.net/home/search/kemView.do?kemId=1169634), [WeareSoft Network](https://github.com/WeareSoft/tech-interview#2-network)

## 출처와 질문 선정 원칙

1. [WeareSoft/tech-interview](https://github.com/WeareSoft/tech-interview): **대표 면접 질문 선정 기준**. Network/Operating System/Database/Security/ETC 목차를 사용. 원문 답을 복제하지 않고 질문 의도를 재구성.
2. [gyoogle/tech-interview-for-developer](https://github.com/gyoogle/tech-interview-for-developer): 기본 개념 체크리스트 및 [Interview List](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md)에서 보완 질문 선별. 두 레포는 교육용 질문집이며 실제 회사·연도별 기출로 표시하지 않는다. 최신 프로토콜/DBMS별 동작 등은 공식문서로 교차 확인.
3. 산업 우선순위 근거: [코스콤 공식 2024 상 채용](https://m.koscom.co.kr/mobile/bbs/B0000001/view.do?menuNo=400011&nttId=29735) 전공시험/코딩/SQL 및 PT, [2024 하 필기 후기](https://community.linkareer.com/pass-review/3927333), [새마을금고중앙회 2026 상 IT 면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/), [토스뱅크 주니어 인터뷰](https://toss.im/tossfeed/article/tossbank-jobs-juniordeveloper), [SKT 2026 SW개발 공고](https://www.saramin.co.kr/zf_user/jobs/view?rec_idx=54832945), [KT 직군별 면접 후기 분석](https://www.jobplanet.co.kr/contents/news-8545). 구체 질문 공개 여부와 신입/직무/전형을 구분하며 2027의 확정 출제나 빈도를 의미하지 않는다.

검토일: 2026-12-23.
