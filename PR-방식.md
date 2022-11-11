## Git Branch 전략

- Git flow
- 브렌치
    - main
    - develop  
        QA가 완료되면 main에 병합
    - feature  
        새로운 기능 개발 → 최종적으로 PR을 거쳐 develop 브랜치에 병합
    - refactor  
        develop에서 코드를 개선하기 위한 브랜치
    - fix    
        develop에서 오류를 수정하기 위한 브랜치

## Label

- PR, issue 에서 사용할 label
- 기능   
    - feature
    - refactor
    - bug
    - test
    - fix
    - chore
- 우선 순위
    - 긴급 - 매우 긴급. 지금 당장 해결해야함. 빌드가 안 됨.
    - 빨리 - 최대한 빠르게 해결해야함. 이 작업을 수행해야 다음 작업을 수행할 수 있음
    - default는 안 담


## PR 템플릿

- PR은 최대한 짧게, issue 태그만 작성하는 방식으로 한다.
- 템플릿
    
    ```markdown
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
    ```
## 버전

| 버전 | 날짜 | 업데이트 내용 |
|:---:|:---:|:---:|
|1.0 | 11 / 10 | 초안 |

