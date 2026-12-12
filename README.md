<h1 align="center">최용성</h1>

<p align="center">
  YongSeong CHOI &nbsp;·&nbsp; <strong>Backend Developer</strong>
</p>

Java와 Spring Boot로 웹 서비스의 백엔드를 개발합니다.<br>
API를 설계할 때는 **무엇을 남기고 무엇을 함께 되돌릴지** 먼저 정합니다. AI 면접에서는 리포트 생성에 실패해도 점수를 유지하고, 배지 지급에 실패하면 레벨 변경도 되돌리도록 구현했습니다.

## [Career Dungeon][career] · AI 모의면접

<img align="right" src="https://raw.githubusercontent.com/Lee1sd/INT2_Team3_Vibe_BE/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/docs/images/career-dungeon-icon.png" width="80" alt="Career Dungeon" />

`2026.07`　팀 · 백엔드　[담당 영역][owner] · [기여 PR][career-prs]

이력서를 바탕으로 모의면접을 진행하고, 합격하면 다음 면접관을 해금하는 서비스입니다.<br>
저는 **답변 채점과 종합 피드백, 신뢰도 게이지와 배지 지급**을 맡고 [진행도·배지 조회 API][progress-api]를 구현했습니다.

- **[채점과 합격 판정][score]**　처음 네 문항의 점수를 유지하고 꼬리질문 한 문항만 새로 채점했습니다. 서버에서 다섯 문항을 100점 만점으로 합산하고 1단계는 60점, 2단계는 80점을 합격선으로 적용했습니다.
- **[리포트 복구][report]**　AI가 리포트 형식을 지키지 못하면 한 번 더 요청해 본문만 교체했습니다. 재요청까지 실패하면 서버가 실제 문답과 평가를 바탕으로 피드백을 작성하도록 했습니다.
- **[진행도와 배지][progress]**　같은 단계의 통과 요청이 겹쳐도 게이지가 한 번만 오르도록 사용자별로 비관적 잠금을 걸었습니다. 레벨 해금과 배지 지급은 한 트랜잭션으로 묶었습니다.

> **[로컬 통합 테스트 10건 모두 피드백 제공][experiment]**<br>
> 합성 이력서 5종에 각각 적합한 답변과 부적합한 답변을 넣어 Claude Haiku 4.5 API로 테스트했습니다. 5건은 모델이 작성한 리포트를 사용했고, 나머지 5건은 서버가 면접 내용으로 재구성했습니다.

<details>
<summary><strong>테스트 코드로 보는 채점과 진행도 처리</strong></summary>

| 테스트 조건 | 기대 결과 |
| --- | --- |
| [2단계에서 모델이 80점을 보고했지만 문항별 합계는 79점][boundary] | 서버 합계인 79점으로 불합격 판정 |
| [리포트 재요청 후 평가가 18점에서 20점으로 변경][retry] | 최초 평가 18점을 유지하고 본문만 교체 |
| [같은 사용자의 1단계 통과 요청을 두 스레드가 동시 처리][concurrency] | 레벨 2, 게이지 30, 배지 1개 |
| [배지 지급에 필요한 기준 데이터가 누락된 상태에서 1단계 통과][rollback] | 레벨 1, 게이지 0, 배지 0개로 롤백 |

</details>

## 그 밖의 프로젝트

### [BootSignal][boot] · 부트캠프 탐색

`2026.05 – 06`　팀 · 백엔드　[기여 PR][boot-prs]

수강 후기 요약과 포트폴리오 초안 생성에 쓰는 [AI 공통 실행기][harness]를 구현했습니다. 두 기능이 입력 검증, OpenAI API 호출 재시도, 실행 이력 기록을 같은 방식으로 처리합니다.

- **[수강 후기 요약][cache]**　과정별 후기 수와 마지막 수집 시각이 모두 같으면 저장된 요약을 반환합니다. 이때 AI 실행기를 호출하지 않는지 [단위 테스트][cache-test]로 확인했습니다.
- **[포트폴리오 초안][draft]**　이력 저장을 [별도 트랜잭션][writer]으로 분리해 저장에 실패해도 사용자가 생성된 초안을 바로 받을 수 있도록 했습니다.
- **[소셜 로그인][auth]**　Google·Kakao 로그인과 JWT 갱신을 구현했습니다. 교체하거나 로그아웃으로 폐기한 리프레시 토큰의 재사용을 차단하는지 [통합 테스트][auth-test]로 확인했습니다.

### [안심동행 · 이음][ieum] · 돌봄 메이트 매칭

`2026.04`　팀 · 백엔드　[기여 PR][ieum-prs]

- **[제안 수락][match]**　메이트가 제안을 수락하면 프로젝트 상태를 변경하고 나머지 대기 제안을 거절합니다. 이 과정을 한 트랜잭션으로 묶고 [저장 결과][match-test]를 검증했습니다.
- **[양방향 리뷰][reviews]**　보호자와 메이트가 서로 리뷰를 남길 수 있도록 중복 확인 기준을 프로젝트와 작성자의 조합으로 바꿨습니다. [받은 리뷰][received]는 수락된 제안에서 상대방을 찾아 조회합니다.

### [GymHelper][gym] · 운동 일지와 월간 통계

`2024.04 시작`　개인 · 풀스택

- **[운동 일지][workout]**　Express와 EJS로 운동명, 중량, 횟수를 기록하고 날짜별로 조회하는 캘린더와 게시글·댓글 기능을 만들었습니다.
- **[월간 통계][stats]**　SQL Server에서 사용자별 운동 기록을 월 단위로 집계했습니다. 신체 부위와 세부 근육별 기록 건수를 Chart.js로 시각화했습니다.

## 기술 스택

| 분야 | 프로젝트에서 사용한 기술 |
| --- | --- |
| 백엔드 | Java · Spring Boot · Spring Security · Spring Data JPA |
| 데이터 | SQL · MySQL · Oracle · SQL Server · H2 · Flyway |
| AI | Claude API · OpenAI API |
| 테스트 | JUnit 5 · Mockito · Spring Boot Test |
| 인프라 | GitHub Actions · Docker · Amazon S3 |
| 웹 | JavaScript · Node.js · Express · EJS · Tailwind CSS · Chart.js |

<p align="center">
  <a href="https://github.com/yongseong123">@yongseong123</a> &nbsp;·&nbsp;
  <a href="https://github.com/yongseong123?tab=repositories">저장소</a> &nbsp;·&nbsp;
  <a href="https://github.com/search?q=author%3Ayongseong123+is%3Apr+is%3Amerged&amp;type=pullrequests">전체 병합 PR</a>
</p>

[career]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE
[owner]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/docs/ai/owners/choi-yongseong.md#L1-L20
[career-prs]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[score]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/151
[report]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/192
[progress]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/49
[experiment]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/docs/ai/ai-experiment-log.md#L811-L821
[boundary]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/src/test/java/com/careerdungeon/domain/judgment/service/JudgmentScoringServiceTest.java#L33-L78
[retry]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/src/test/java/com/careerdungeon/global/llm/LlmInvocationServiceRetryTest.java#L486-L517
[concurrency]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/src/test/java/com/careerdungeon/domain/progress/service/StageProgressionTransactionTest.java#L99-L135
[boot]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE
[boot-prs]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[cache]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/93
[cache-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/test/java/com/bootsignal/domain/ai/review/service/ReviewSummaryServiceTest.java#L104-L146
[draft]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/main/java/com/bootsignal/domain/ai/portfolio/service/PortfolioDraftService.java#L39-L89
[writer]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/main/java/com/bootsignal/domain/ai/portfolio/service/PortfolioDraftHistoryWriter.java#L19-L25
[auth]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/18
[ieum]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE
[ieum-prs]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[match]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/main/java/com/ieum/ansimdonghaeng/domain/proposal/service/ProposalService.java#L102-L131
[reviews]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pull/24
[received]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pull/35
[gym]: https://github.com/yongseong123/GymHelper
[workout]: https://github.com/yongseong123/GymHelper/blob/ea27fb69d1a6f255c1753b2018c28032f5f0aaef/model/worksModel.js#L3-L65
[stats]: https://github.com/yongseong123/GymHelper/blob/ea27fb69d1a6f255c1753b2018c28032f5f0aaef/model/worksModel.js#L144-L178
[progress-api]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/103
[rollback]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/src/test/java/com/careerdungeon/domain/progress/service/StageProgressionTransactionTest.java#L86-L98
[harness]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/24
[auth-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/test/java/com/bootsignal/domain/auth/controller/AuthRefreshTokenIntegrationTest.java#L56-L101
[match-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/test/java/com/ieum/ansimdonghaeng/domain/proposal/ProposalControllerIntegrationTest.java#L231-L260
