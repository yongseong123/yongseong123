## 🧑🏻‍💻 YongSeong CHOI's GitHub

안녕하세요! **Java**와 **Spring Boot**로 웹 서비스를 만드는 백엔드 개발자 최용성입니다.<br>
인증과 AI 연동을 주로 맡아 왔습니다. 동시 요청과 외부 API 오류에 대비한 설계에 관심이 있습니다.

## 📖 Projects

<table>
  <thead>
    <tr><th width="220" align="left">프로젝트</th><th width="484" align="left">서비스와 역할</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/Lee1sd/INT2_Team3_Vibe_BE">Career Dungeon</a></strong><br><code>2026.07</code></td>
      <td>이력서 맞춤 AI 면접<br>4인 팀 · 백엔드</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE">BootSignal</a></strong><br><code>2026.05–06</code></td>
      <td>부트캠프 후기 비교<br>5인 팀 · 백엔드</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE">안심동행 · 이음</a></strong><br><code>2026.04</code></td>
      <td>돌봄 메이트 매칭<br>4인 팀 · 백엔드</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/yongseong123/GymHelper">GymHelper</a></strong><br><code>2024.04 시작</code></td>
      <td>운동 일지와 월간 통계<br>개인 · 풀스택</td>
    </tr>
  </tbody>
</table>

## 🧩 Main Contributions

<details>
<summary><strong>Career Dungeon</strong>　채점 · 리포트 복구 · 해금</summary>

- **[채점][score]**　첫 네 문항의 점수를 유지하고 꼬리질문만 새로 채점했습니다. 서버가 다섯 문항을 합산해 1단계 60점, 2단계 80점을 기준으로 합격을 판정합니다.
- **[리포트 복구][report]**　AI 리포트 형식이 잘못되면 점수는 보존하고 본문만 교체했습니다. 재요청도 실패하면 서버가 실제 문답과 평가로 피드백을 구성합니다.
- **[진행도와 배지][progress]**　비관적 잠금으로 신뢰도 게이지 중복 상승을 막고, 레벨 해금과 배지 지급을 한 트랜잭션으로 묶었습니다.

> [Claude API 로컬 통합 테스트][experiment]에서 합성 이력서 5종으로 답변 10건을 평가했습니다. 모델이 작성한 5건과 서버가 복구한 5건 모두 피드백을 제공했습니다.

[진행도·배지 API][progress-api] · [채점 경계값 테스트][boundary] · [동시성·롤백 테스트][concurrency] · [기여 PR][career-prs]

</details>

<details>
<summary><strong>BootSignal</strong>　후기 요약 · 초안 생성 · 인증</summary>

- **[AI 공통 실행기][harness]**　후기 요약과 초안 생성의 입력 검증, 재시도, 실행 기록을 한곳에서 처리했습니다.
- **[후기 캐시][cache]**　후기 수와 마지막 수집 시각이 그대로면 OpenAI API를 다시 호출하지 않고 저장한 요약을 반환합니다.
- **[초안 이력][draft]**　이력 저장을 [별도 트랜잭션][writer]으로 분리해 저장에 실패해도 생성한 초안을 반환합니다.
- **[인증][auth]**　Google·Kakao 로그인과 JWT 갱신을 구현하고 교체·폐기한 리프레시 토큰의 재사용을 차단했습니다.

[캐시 테스트][cache-test] · [인증 통합 테스트][auth-test] · [기여 PR][boot-prs]

</details>

<details>
<summary><strong>안심동행 · 이음</strong>　제안 수락 · 양방향 리뷰</summary>

- **[제안 수락][match]**　한 제안을 수락하면 프로젝트 상태를 변경하고 다른 대기 제안은 거절하도록 한 트랜잭션에서 처리했습니다.
- **[양방향 리뷰][reviews]**　보호자와 메이트가 각각 리뷰를 쓸 수 있도록 프로젝트와 작성자를 함께 확인해 중복 작성을 막았습니다.

[매칭 통합 테스트][match-test] · [받은 리뷰 조회][received] · [기여 PR][ieum-prs]

</details>

<details>
<summary><strong>GymHelper</strong>　운동 기록 · 통계 · 커뮤니티</summary>

- **[운동 일지][workout]**　Express와 EJS로 중량과 횟수를 기록하는 일지, 날짜별 캘린더, 게시글과 댓글 기능을 만들었습니다.
- **[월간 통계][stats]**　SQL Server에서 사용자별 운동 기록을 부위와 세부 근육별로 집계해 Chart.js로 시각화했습니다.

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
- **Backend**　`Spring Boot` `Spring Security` `Spring Data JPA` `Express.js`
- **Database**　`MySQL` `Oracle` `SQL Server` `SQLite` `H2`
- **AI & Data**　`Claude API` `OpenAI API` `Jsoup`
- **Test & Infra**　`JUnit 5` `Mockito` `Flyway` `Docker` `GitHub Actions` `AWS S3`

## 🔥 Activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yongseong123&amp;theme=github_dark" width="704" alt="yongseong123의 최근 1년 GitHub 기여 활동">
</p>

## 📫 Contact

**GitHub**　[@yongseong123](https://github.com/yongseong123)

[score]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/151
[report]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/192
[progress]: https://github.com/Lee1sd/INT2_Team3_Vibe_BE/pull/49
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
[cache-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/test/java/com/bootsignal/domain/ai/review/service/ReviewSummaryServiceTest.java#L104-L146
[auth-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/blob/5f1e8a4919959b0dfb1244a2e3f853df2f4670bb/src/test/java/com/bootsignal/domain/auth/controller/AuthRefreshTokenIntegrationTest.java#L56-L101
[boot-prs]: https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team5_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[match]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/main/java/com/ieum/ansimdonghaeng/domain/proposal/service/ProposalService.java#L102-L131
[reviews]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pull/24
[match-test]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/blob/0977e5edea2fce12a58e60315493566a934abfa5/src/test/java/com/ieum/ansimdonghaeng/domain/proposal/ProposalControllerIntegrationTest.java#L231-L260
[received]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pull/35
[ieum-prs]: https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team4_BE/pulls?q=is%3Apr+is%3Amerged+author%3Ayongseong123
[workout]: https://github.com/yongseong123/GymHelper/blob/ea27fb69d1a6f255c1753b2018c28032f5f0aaef/model/worksModel.js#L3-L65
[stats]: https://github.com/yongseong123/GymHelper/blob/ea27fb69d1a6f255c1753b2018c28032f5f0aaef/model/worksModel.js#L144-L178
