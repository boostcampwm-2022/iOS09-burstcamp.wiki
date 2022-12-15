<h2>When?</h2>
<p>이슈 하나 해결했을 때 PR 생성</p>
<h2>Git Branch 전략</h2>
<p>GitFlow</p>


Branch | Role
-- | --
main |  
develop | QA가 완료되면 main에 병합
feature | 새로운 기능 개발 → 최종적으로 PR을 거쳐 develop 브랜치에 병합
refactor | develop에서 코드를 개선하기 위한 브랜치
fix | develop에서 오류를 수정하기 위한 브랜치


<p>MVP 이외에는 추가적인 논의 필요</p>
<h2>PR 템플릿</h2>
<ul>
<li>
<p>PR은 최대한 짧게, issue 태그만 작성하는 방식으로 한다.</p>
</li>
<li>
<p>템플릿</p>
<pre>


<code class="language-markdown">
## 관련 이슈
// 이슈 번호 #000 작성
close #1 

## 내용
// 로직 설명
// 필요시 스크린샷 첨부

## 리뷰어가 확인할 사항
// 중점적으로 봐주면 좋을 사항
// ex) ㅇㅇㅇㅇ하려고 Combine 사용했는데 제대로 사용하고 있는건가요?
## 기타
// 레퍼런스 혹은 패키지 설치 등
</code></pre>
</li>
</ul>


## 버전

| 버전 | 날짜 | 업데이트 내용 |
|:---:|:---:|:---:|
|1.0 | 11 / 10 | 초안 |
|1.1 | 11 / 18 | `라벨` 업데이트 / `마일스톤` 추가 / `프로젝트` / When 추가 |
