<h1> 📡 ixi-U </h1>
<ul>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D-%EC%84%A0%ED%83%9D-%EC%9D%B4%EC%9C%A0"> 🛠️ 기술 스택 선택 이유</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%93%91-Team-Convention"> 📑 Team Convention</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%97%93%EF%B8%8F-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%9D%BC%EC%A0%95"> 🗓️ 프로젝트 일정 </a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%8F%97%EF%B8%8F-Graph-DB-%EC%84%A4%EA%B3%84"> 🏗️ Graph DB 설계 </a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%92%AC-AI-%EC%B1%97%EB%B4%87-%EA%B0%9C%EB%B0%9C"> 💬 AI 챗봇 개발</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%9A%A8-%EA%B8%88%EC%B9%99%EC%96%B4-%ED%95%84%ED%84%B0%EB%A7%81-%EA%B0%9C%EB%B0%9C"> 🚨 금칙어 필터링 개발</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%94%A7-Cypher-%EC%BF%BC%EB%A6%AC-%ED%8A%9C%EB%8B%9D"> 🔧 Cypher 쿼리 튜닝</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%92%A8-Redis-%EC%BA%90%EC%8B%B1"> 💨 Redis 캐싱</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%93%84-CypherDSL"> 📄 CypherDSL</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%94%92-Social-Login-&-%EC%9D%B8%EC%A6%9D-%EC%9D%B8%EA%B0%80"> 🔐 Social Login & 인증/인가</a></li>
<li><a href="https://github.com/ixi-U/ixi-U-be/wiki/%F0%9F%91%B7-%EC%9D%B8%ED%94%84%EB%9D%BC-&-CI-CD"> 👷 인프라 & CI/CD </a></li>

</ul>

# ✅ Git 컨벤션 가이드 (Commit / PR / Issue)</strong></h2>
> 협업 효율을 높이고 일관된 작업 기록을 남기기 위해 아래와 같은 Git 컨벤션을 따릅니다.

## 🧷 이슈 작성 규칙
- 이슈 제목 형식: `[DP-번호] 팝업 조회 API 개발 (번호는 자동으로 붙음 → 내용만 작성)`
- 이슈 내용에는 다음을 포함합니다:
  - 작업 목적 및 배경
  - 작업 상세 내용 (To-do list)
  - 예상 결과물

## 🌿 브랜치 네이밍 규칙
> 브랜치는 이슈 번호 기반으로 생성합니다.
- 기능 개발: feat/DP-103-popup-api
- 버그 수정: fix/DP-108-date-bug
- 리팩토링: refactor/DP-110-dto-structure
- 기타 작업: chore/DP-115-rename-fields

## ✅ 커밋 메시지 작성 규칙
> 커밋 메시지는 다음 형식을 따릅니다: `타입: [DP-지라 이슈번호] 타입: 작업 내용 #깃허브 이슈번호`

ex) [DP-102] feat: 팝업스토어 조회 API 구현 #46

구성 설명:
- **타입**: feat / fix / refactor 등 (아래 참고)
- **[DP-번호]**: 작업 이슈 또는 브랜치 번호
- **작업 내용**: 실제 수행한 작업에 대한 간결한 설명
- **#번호**: 연결할 이슈 또는 PR 번호

💡 위와 같이 작성하면 PR 타임라인에 ✨ 한 줄 요약으로 표시되고, 자동으로 이슈와 연결됩니다.

### 📌 커밋 태그 종류

태그 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 리팩토링 (기능 변화 없음)
docs | 문서 또는 주석 작업
test | 테스트 코드 추가 및 수정
chore | 기타 작업 (빌드, 설정 등)
style | CSS / 스타일 수정
delete | 기능 또는 코드 삭제
move | 파일 또는 코드 이동
update | 기존 기능 개선 또는 확장


## 🔁 Pull Request (PR) 작성 규칙
> PR 제목은 커밋 메시지 형식을 따릅니다: `[DP-이슈번호] 타입: 작업 내용 #이슈번호`

ex) [DP-77] feat: 로그인 기능 구현 #23

- PR은 반드시 코드 리뷰 후 <code>Approve</code> 받은 뒤 merge합니다.
<li><code>main</code>, <code>dev</code> 브랜치에는 직접 push 하지 않고, PR을 통해서만 병합합니다.</li>
<li>PR에는 관련 이슈를 <code>#번호</code> 형태로 연결해 주세요.</li>
<li>모든 작업은 해당 이슈에서 시작하여, 브랜치를 따서 작업합니다.</li>
</ul>
`.github/PULL_REQUEST_TEMPLATE.md`

```
<pre><code class="language-markdown">## 📌 작업 개요

&lt;!-- 어떤 기능/버그를 작업했는지 간단히 설명해주세요 --&gt;
- 

## ✨ 기타 참고 사항

&lt;!-- 리뷰어가 참고해야 할 사항이나, 보완 예정인 내용이 있다면 작성해주세요 --&gt;
- 

## 🔗 관련 이슈

&lt;!-- 해당 PR이 어떤 이슈와 연결되는지 명시해주세요 --&gt;

- close #

## ✅ 체크리스트

- PR 템플릿에 맞추어 작성했나요?
- PR에 적절한 라벨을 선택했나요?
- Jira 티켓 아이디가 PR 제목과또는 커밋 메시지에 포함되어 있나요?
- 변경 내용에 대한 테스트를 진행했나요?
- `application.yml` 파일을 수정했다면, Notion에 업로드 및 공유했나요?
- 로컬 서버에서 정상 동작을 확인했나요?
- 불필요한 코드는 삭제했나요?
</code></pre>
```
## 🤝 협업을 위한 Git 규칙 요약
- 항상 이슈 → 브랜치 생성 → PR → 리뷰 → Merge</strong> 흐름을 따릅니다.
- 커밋 메시지는 <strong>명확하고 의미 있게 작성</strong>합니다.
- ❌ <code>fix: 수정함</code>, <code>chore: 작업</code> ← 지양</li>
- ✅ <code>fix: EVER-101 응답값에 status 추가 #55</code></li>
- PR과 이슈 제목, 커밋 메시지의 형식을 통일해 팀원 간 이력을 쉽게 파악할 수 있도록 합니다.

### Merge하기 전에 꼭 작업 브랜치에 Develop 먼저 머지하기
#PR을 생성한 상태 || 작업 완료 후 PR 생성하기 전
git checkout develop
git pull
git checkout {작업한 브랜치}
git merge develop
#Conflict 해결
git push
</code></pre>
<!-- notionvc: a77d10d1-fb5a-4961-84db-54bef7464f61 -->