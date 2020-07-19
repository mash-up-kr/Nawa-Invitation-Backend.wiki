# Branch Naming

- master branch
    - master
- release branch
    - release/{version number}
    - ex: release/1.0.0
- hotfix branch
    - hotfix/{version number}
    - ex: hotfix/1.0.1
- develop branch
    - develop
- feature branch
    - feat/{issue number}/{feature description}
    - ex: feat/#1/list-api

# Commit Template
## Template

[Prefix] commit title

commit article

## Example

```
[Feat] Implement API

- Implement new API
- Close #1
```

# Git prefix

[Feat]: 새로운 기능  
[Bug]: 버그 수정  
[Fix]: 버그 수정을 제외한 모든 수정  
[Depend]: 디펜던시 추가  
[Test]: 테스트 코드 관련 커밋  
[Doc]: 문서, 주석, 리드미 작성  

# Git Strategy

## Git flow 

![git-flow](https://nvie.com/img/git-model@2x.png)

- 참고
    - [Git-flow](https://nvie.com/posts/a-successful-git-branching-model/)
    - [좋은 커밋을 위한 7가지 약속](https://meetup.toast.com/posts/106)


