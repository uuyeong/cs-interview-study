# CS 스터디

CS 필수 개념을 공부하고, 서로의 학습 자료를 바탕으로 모의 기술면접을 진행합니다.

## 커리큘럼

| 주차 | 주제 | 참여 | 학습 방향 |
|---|---|---|---|
| [W01](curriculum/CS-W01-architecture.md) | 컴퓨터구조 — CPU·메모리·데이터 표현 | 공통 | 명령어 실행과 메모리 계층 |
| [W02](curriculum/CS-W02-os-process-concurrency.md) | 운영체제 I — 프로세스·스레드·동시성 | 공통 | 스케줄링과 동기화 |
| [W03](curriculum/CS-W03-os-memory-io.md) | 운영체제 II — 가상 메모리·파일·I/O | 공통 | 메모리 관리와 입출력 |
| [W04](curriculum/CS-W04-os-pintos.md) | 운영체제 III — Pintos 과제 복습 | 공통 | Pintos에서 W02–W03 개념 복습 |
| [W05](curriculum/CS-W05-database-storage-query.md) | 데이터베이스 I — 모델링·저장 구조·쿼리 성능 | 공통 | 데이터 모델링과 인덱스 |
| [W06](curriculum/CS-W06-database-transaction-recovery.md) | 데이터베이스 II — 트랜잭션·동시성·복구 | 공통 | 트랜잭션 격리와 장애 복구 |
| [W07](curriculum/CS-W07-network-transport.md) | 네트워크 I — 계층·IP·TCP/UDP | 공통 | 계층별 전달과 TCP 연결 |
| [W08](curriculum/CS-W08-network-web-infra.md) | 네트워크 II — HTTP·웹 통신·서비스 인프라 | 공통 | 웹 요청 흐름과 누적 질문 복습 |
| [W09](curriculum/CS-W09-security.md) | 정보보안 — 암호·인증·웹 보안 | 선택 | 정보보안 기초 |

전원이 W01–W08의 필수(Core) 개념을 공부합니다. 개인 심화(Extra)와 W09 정보보안은 자유롭게 선택합니다. [전체 커리큘럼](curriculum/CS-ROADMAP.md)

## 진행 방식

1. 필수 개념을 자신의 말로 설명할 수 있을 때까지 공부하고, 모임에서 함께 다룰 질문을 준비합니다. 원하면 개인 프로젝트나 과제 경험을 연결해 정리합니다.
2. 각자 이 저장소를 fork하고, Markdown 노트나 블로그 글 링크 등으로 학습 내용을 공유합니다. 개인 포크의 `main`에 커밋하고 모임 전에 원본 저장소의 `main`으로 PR을 제출합니다. 다음 주차에는 이전 PR이 병합된 원본 `main`을 먼저 pull한 뒤 새 학습 내용을 커밋합니다.
3. 모임은 약 10분간 어려웠던 점을 나누는 것으로 시작합니다. 지난 모임에서 여럿이 답하기 어려웠던 질문은 함께 복습하고, 개인별로 답하지 못한 질문은 그 사람의 면접에서 다시 묻습니다. 5명이 모이면 무작위로 2명·3명 팀을 정해 한 자리에서 두 차례 면접을 진행하고 역할을 바꿉니다.
4. 참석자 모두가 동의하면 모의면접을 AI로 녹음합니다. 모임을 마칠 때 각자 답하기 어려웠던 질문을 다시 짚고, 공용 노션에 공통 복습과 개인 재질문을 남깁니다. 면접 질문과 실제 답변 요약도 각 지원자가 확인한 뒤 주차별로 함께 기록합니다.

주차별 Markdown이 하나면 `notes/{github-id}/Wxx.md`, 여러 개면 `notes/{github-id}/Wxx/`에 둡니다. 블로그에 정리했다면 Markdown에 글 링크만 적어도 됩니다. 학습 커밋에는 본인의 해당 주차 자료만 포함합니다. [스터디 운영 규칙](CONTRIBUTING.md) · [참고 자료](RESOURCES.md)
