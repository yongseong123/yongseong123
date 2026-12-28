## 🧑🏻‍💻 YongSeong CHOI's GitHub

안녕하세요! **Java**와 **Spring Boot**로 웹 서비스를 만드는 백엔드 개발자 최용성입니다.<br>
인증과 AI 연동을 주로 맡아 왔습니다. 동시 요청과 외부 API 오류에 대비한 설계에 관심이 있습니다.

AI 응답이 실패해도 사용자가 결과를 받을 수 있게 하고, 함께 바뀌어야 하는 데이터는 한 트랜잭션으로 묶었습니다.<br>
맡은 작업에는 PR과 코드, 테스트 링크를 함께 달았습니다.

## 📖 Projects

<table>
  <thead>
    <tr><th width="220" align="left">프로젝트</th><th width="484" align="left">서비스와 역할</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/Lee1sd/INT2_Team3_Vibe_BE">Career Dungeon</a></strong><br><code>2026.07</code></td>
      <td>이력서 맞춤 AI 면접<br>4인 팀 · 백엔드<br>채점, 진행도와 배지, AI 리포트 복구</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE">BootSignal</a></strong><br><code>2026.05–06</code></td>
      <td>부트캠프 후기 비교<br>5인 팀 · 백엔드<br>AI 후기 요약과 초안 생성, 로그인과 토큰 관리</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE">안심동행 · 이음</a></strong><br><code>2026.04</code></td>
      <td>돌봄 메이트 매칭<br>4인 팀 · 백엔드<br>의뢰와 제안 수락, 메이트 검색, 양방향 리뷰</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/yongseong123/GymHelper">GymHelper</a></strong><br><code>2024.04 시작</code></td>
      <td>운동 일지와 월간 통계<br>개인 · 풀스택<br>화면, API, DB 전체</td>
    </tr>
  </tbody>
</table>

## 🔍 Problem Solving

<table>
  <thead>
    <tr><th width="220" align="left">상황</th><th width="484" align="left">해결 과정</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>동시에 들어온 해금 요청</strong><br><code>Career Dungeon</code></td>
      <td><strong>문제</strong>　같은 단계의 통과 요청이 겹치면 게이지와 배지가 두 번 반영될 수 있습니다.<br><strong>해결</strong>　진행도 행을 비관적 잠금으로 읽고, 배지 지급까지 한 트랜잭션으로 묶었습니다.<br><strong>확인</strong>　두 요청을 동시에 실행해도 배지는 1건만 지급되고, 지급에 실패하면 레벨과 게이지도 되돌아가는지 <a href="https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/src/test/java/com/careerdungeon/domain/progress/service/StageProgressionTransactionTest.java#L86-L127">테스트</a>했습니다.</td>
    </tr>
    <tr>
      <td><strong>형식이 잘못된 AI 리포트</strong><br><code>Career Dungeon</code></td>
      <td><strong>문제</strong>　채점은 끝났는데 AI가 리포트 형식을 어겨 고정 안내문만 보일 수 있었습니다.<br><strong>해결</strong>　검증을 느슨하게 하거나 AI 호출을 늘리는 대신, 서버가 실제 문답과 평가로 리포트를 만들게 했습니다. <a href="https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/docs/adr/ADR-025-scoring-input-boundary-contextual-report-fallback.md">설계 기록</a><br><strong>확인</strong>　합성 이력서 5종으로 답변 10건을 평가해 모두 피드백을 제공했습니다. <a href="https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/docs/ai/ai-experiment-log.md#L811-L821">실험 기록</a></td>
    </tr>
    <tr>
      <td><strong>요청마다 반복되는 AI 요약</strong><br><code>BootSignal</code></td>
      <td><strong>문제</strong>　후기가 그대로여도 요약을 요청할 때마다 OpenAI API를 호출했습니다.<br><strong>해결</strong>　과정별 요약을 MySQL에 저장하고 후기 수나 마지막 수집 시각이 달라질 때만 다시 만듭니다. 본문이 없는 후기가 추가돼도 변경을 감지합니다.<br><strong>확인</strong>　저장한 요약을 쓸 때 AI를 호출하지 않는지 <a href="https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/test/java/com/bootsignal/domain/ai/review/service/ReviewSummaryServiceTest.java#L103-L129">테스트</a>했습니다. 후기 수와 수집 시각이 그대로인 본문 수정은 아직 감지하지 못합니다.</td>
    </tr>
    <tr>
      <td><strong>하나만 수락해야 하는 제안</strong><br><code>안심동행 · 이음</code></td>
      <td><strong>문제</strong>　제안 하나만 수락 처리하면 같은 의뢰의 다른 제안은 대기 상태로 남습니다.<br><strong>해결</strong>　제안과 프로젝트를 잠그고 상태를 확인한 뒤, 수락과 나머지 제안의 거절을 한 트랜잭션에서 처리했습니다.<br><strong>확인</strong>　API 응답과 DB 상태를 함께 <a href="https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/test/java/com/ieum/ansimdonghaeng/domain/proposal/ProposalControllerIntegrationTest.java#L212-L296">테스트</a>했습니다. 이미 처리된 제안을 수락하면 400, 다른 메이트의 제안을 조회하면 403을 반환합니다.</td>
    </tr>
  </tbody>
</table>

> 해금은 두 요청을 동시에, 제안 수락은 한 건씩 보내 H2에서 테스트했습니다. 실제 MySQL과 Oracle에서 동시 요청을 보내는 검증은 남은 과제입니다.

## 🧩 Main Contributions

<details>
<summary><strong>Career Dungeon</strong>　채점 · 리포트 복구 · 해금 · 코드 리뷰</summary>

- **[채점][score]**　첫 네 문항의 점수를 유지하고 꼬리질문만 새로 채점했습니다. 서버가 다섯 문항을 합산해 1단계 60점, 2단계 80점을 기준으로 합격을 판정합니다.
- **[리포트 복구][report]**　AI 리포트가 형식을 어기고 재요청도 실패하면 서버가 실제 문답과 평가로 피드백을 구성합니다. 재요청이 통신 오류로 끝나도 확정한 점수는 그대로 반환합니다.
- **[채점 입력 분리][input-boundary]**　지원자의 답변에 명령문이 있어도 채점 지시와 구분되도록 질문과 답변을 JSON 데이터로 분리해 전달했습니다.
- **[진행도와 배지][progress]**　비관적 잠금으로 신뢰도 게이지 중복 상승을 막고, 레벨 해금과 배지 지급을 한 트랜잭션으로 묶었습니다.
- **[기존 가입자 보정][backfill]**　배지 기능보다 먼저 가입한 사용자에게 빠져 있던 진행도와 첫 배지를 Flyway로 추가했습니다. 기존 레벨과 게이지는 바꾸지 않았습니다.
- **[코드 리뷰 반영][review]**　처음에는 채점 서비스가 LLM 호출까지 맡았습니다. 면접 기능을 맡은 팀원의 리뷰를 받은 뒤 LLM 호출은 면접 모듈로 돌려보내고, 채점 모듈은 점수 계산과 판정 저장만 맡도록 고쳤습니다.

> [Claude API 로컬 통합 테스트][experiment]에서 합성 이력서 5종으로 답변 10건을 평가했습니다. 모델이 작성한 5건과 서버가 복구한 5건 모두 피드백을 제공했습니다.

[진행도·배지 API][progress-api] · [채점 경계값 테스트][boundary] · [동시성·롤백 테스트][concurrency] · [기여 PR][career-prs]

</details>

<details>
<summary><strong>BootSignal</strong>　후기 요약 · 초안 생성 · 인증 · 파일 저장</summary>

- **[AI 공통 실행기][harness]**　후기 요약과 초안 생성의 입력 검증, 재시도, 실행 기록을 한곳에서 처리했습니다.
- **[후기 캐시][cache]**　후기 수와 마지막 수집 시각이 그대로면 OpenAI API를 다시 호출하지 않고 저장한 요약을 반환합니다.
- **[초안 이력][draft]**　이력 저장을 [별도 트랜잭션][writer]으로 분리해 저장에 실패해도 생성한 초안을 반환합니다.
- **[인증][auth]**　Google·Kakao 로그인과 JWT 갱신을 구현하고 교체·폐기한 리프레시 토큰의 재사용을 차단했습니다.
- **[파일 저장][s3]**　프로필 이미지와 수강 인증 자료를 S3에 저장하도록 연동했습니다. 인증 자료는 DB에 파일 대신 S3 키만 남깁니다.
- **[과정 목록][course-list]**　기관 이미지, 만족도, 취업률, 별점이 모두 있는 과정을 먼저 보여 주는 조회 옵션을 추가했습니다.

[캐시 테스트][cache-test] · [인증 통합 테스트][auth-test] · [기여 PR][boot-prs]

</details>

<details>
<summary><strong>안심동행 · 이음</strong>　제안 수락 · 양방향 리뷰 · 검색 · 파일 조회</summary>

- **[제안 수락][match]**　한 제안을 수락하면 프로젝트 상태를 변경하고 다른 대기 제안은 거절하도록 한 트랜잭션에서 처리했습니다.
- **[양방향 리뷰][reviews]**　보호자와 메이트가 각각 리뷰를 쓸 수 있도록 프로젝트와 작성자를 함께 확인해 중복 작성을 막았습니다.
- **[메이트 검색][mate-search]**　키워드, 지역, 유형 조건을 조합하는 검색을 네이티브 쿼리로 구현했습니다. [의뢰 목록][project-query]은 QueryDSL로 조회합니다.
- **[첨부파일 조회][file]**　파일을 DB에 저장하도록 바꾼 뒤에도 이전 파일을 내려받을 수 있게 했습니다. DB에 파일이 없으면 기존 저장 경로에서 읽습니다.

[매칭 통합 테스트][match-test] · [받은 리뷰 조회][received] · [기여 PR][ieum-prs]

</details>

<details>
<summary><strong>GymHelper</strong>　운동 기록 · 통계 · 커뮤니티</summary>

- **[운동 일지][workout]**　Express와 EJS로 중량과 횟수를 기록하는 일지, 날짜별 캘린더, 게시글과 댓글 기능을 만들었습니다.
- **[월간 통계][stats]**　SQL Server에서 사용자별 운동 기록을 부위와 세부 근육별로 집계해 Chart.js로 시각화했습니다.
- **[기록 등록 개선][workout-tx]**　따로 실행하던 순번 조회와 기록 저장을 한 트랜잭션으로 묶고, 저장에 실패하면 롤백하도록 고쳤습니다. 동시에 등록할 때 순번이 겹칠 가능성은 남아 있습니다.

</details>

## 📌 Featured Repositories

<p align="center">
  <a href="https://github.com/Lee1sd/INT2_Team3_Vibe_BE"><img src="./assets/career-dungeon.svg" width="350" alt="Career Dungeon · Java, Spring Boot, MySQL"></a>
  <a href="https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE"><img src="./assets/bootsignal.svg" width="350" alt="BootSignal · Java, Spring Boot, OpenAI"></a>
  <a href="https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE"><img src="./assets/ieum.svg" width="350" alt="안심동행 · 이음 · Java, Spring Boot, Oracle"></a>
  <a href="https://github.com/yongseong123/GymHelper"><img src="./assets/gymhelper.svg" width="350" alt="GymHelper · JavaScript, Express, SQL Server"></a>
</p>

## ⚒️ Tech Stack

- **Language**　`Java` `JavaScript` `SQL`
- **Backend**　`Spring Boot` `Spring Security` `Spring Data JPA` `QueryDSL` `Express.js`
- **Auth**　`JWT` `OAuth 2.0`
- **Database**　`MySQL` `Oracle` `SQL Server` `SQLite` `H2`
- **AI & Data**　`Claude API` `OpenAI API` `Jsoup`
- **Test & Infra**　`JUnit 5` `Mockito` `MockMvc` `Flyway` `Docker` `GitHub Actions` `AWS S3`

## 🎓 Experience & Education

<table>
  <thead>
    <tr><th width="220" align="left">활동</th><th width="484" align="left">내용</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>그렙 인턴 프로그램</strong><br><code>2026.07</code></td>
      <td>AI Project Internship 수료<br>Career Dungeon 백엔드 개발</td>
    </tr>
    <tr>
      <td><strong>프로그래머스 데브코스</strong><br><code>2025.12–2026.07</code></td>
      <td>생성형 AI 활용 백엔드 개발 5기 수료 · 875시간<br>BootSignal, 안심동행 · 이음 개발</td>
    </tr>
    <tr>
      <td><strong>동국대학교 WISE캠퍼스</strong><br><code>2019.03–2025.02</code></td>
      <td>ICT·빅데이터학부 컴퓨터공학전공 졸업</td>
    </tr>
    <tr>
      <td><strong>자격</strong></td>
      <td>SQL 개발자(SQLD) · 2024.06<br>정보처리기사 필기 합격</td>
    </tr>
  </tbody>
</table>

## 🔥 Activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yongseong123&amp;theme=github_dark" width="704" alt="yongseong123의 최근 1년 GitHub 기여 활동">
</p>

## 📫 Contact

**GitHub**　[@yongseong123](https://github.com/yongseong123)

[score]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/151
[report]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/192
[input-boundary]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/docs/adr/ADR-025-scoring-input-boundary-contextual-report-fallback.md
[progress]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/49
[backfill]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/141
[review]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/82
[experiment]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/docs/ai/ai-experiment-log.md#L811-L821
[progress-api]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/103
[boundary]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/src/test/java/com/careerdungeon/domain/judgment/service/JudgmentScoringServiceTest.java#L33-L78
[concurrency]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/blob/44883cfdb68d5cff784622b4ee9f8a65bfe603d2/src/test/java/com/careerdungeon/domain/progress/service/StageProgressionTransactionTest.java#L86-L135
[career-prs]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[harness]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/24
[cache]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/93
[draft]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/main/java/com/bootsignal/domain/ai/portfolio/service/PortfolioDraftService.java#L39-L89
[writer]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/main/java/com/bootsignal/domain/ai/portfolio/service/PortfolioDraftHistoryWriter.java#L19-L25
[auth]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/18
[s3]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/98
[course-list]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pull/113
[cache-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/test/java/com/bootsignal/domain/ai/review/service/ReviewSummaryServiceTest.java#L104-L146
[auth-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/test/java/com/bootsignal/domain/auth/controller/AuthRefreshTokenIntegrationTest.java#L56-L101
[boot-prs]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[match]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/main/java/com/ieum/ansimdonghaeng/domain/proposal/service/ProposalService.java#L102-L131
[reviews]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pull/24
[mate-search]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/main/java/com/ieum/ansimdonghaeng/domain/freelancer/repository/FreelancerQueryRepositoryImpl.java#L37
[project-query]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/main/java/com/ieum/ansimdonghaeng/domain/project/repository/ProjectQueryRepositoryImpl.java
[file]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/main/java/com/ieum/ansimdonghaeng/domain/file/service/FileService.java#L92-L120
[match-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/test/java/com/ieum/ansimdonghaeng/domain/proposal/ProposalControllerIntegrationTest.java#L231-L260
[received]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pull/35
[ieum-prs]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[workout]: https://github.com/yongseong123/GymHelper/blob/ea27fb69d1a6f255c1753b2018c28032f5f0aaef/model/worksModel.js#L3-L65
[stats]: https://github.com/yongseong123/GymHelper/blob/ea27fb69d1a6f255c1753b2018c28032f5f0aaef/model/worksModel.js#L144-L178
[workout-tx]: https://github.com/yongseong123/GymHelper/commit/ea27fb69d1a6f255c1753b2018c28032f5f0aaef
