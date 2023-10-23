## ⭐️ 기본 세팅하기
### 프로젝트 포크(Fork)하기

### Local 환경에 포크된 레포지터리 `Clone`하기
```markdown
git clone <생성된 repository 주소>
```

### 풀리퀘스트 등록전에 개인 레포지터리 최신화 시키기
최신 내용을 반영하기 위해서는 원본 레포지터리를 `upstream`등록이 필요합니다.
```markdown
// 원본 repo 등록하기
git remote add upstream https://github.com/study-from-goorm/computer_science.git
// origin정보와 upstream 정보확인하기
git remote -v

// 원본으로부터 최신 정보 받아오기
git fetch upstream
// 최신 정보를 반영시킬 브랜치로 이동하기
git checkout main
// merge 하기
git merge upstream/main

// 내 저장소도 최신화 시켜주기
git push origin main
```

## ⭐️ 컨트리뷰션 내용 가이드
- 추가하고자 하는 내용에 대한 **상위 키워드가 이미 존재한다면** 이미 존재하는 폴더 하위에 **추가할 폴더**를 추가해주세요.
- 만약, **상위 키워드**가 존재하지 않는다면 자유롭게 **카테고리**를 만들어서 추가해주세요.

## ⭐️ 풀리퀘스트시 내용을 작성해 주세요.
- 추가한 내용에 대해 간단히 설명해 주세요.

## ⭐️ 풀리퀘스트 & 이슈는 자유롭게 이용해주세요.
- 이미 추가된 내용에 대해 **수정** 또는 **추가**하고자 할때는 만들어진 파일이라도 자유롭게 **풀 리퀘스트** 요청해주세요!
- 풀리퀘스트가 아니면 이슈를 자유롭게 등록해주셔도 됩니다.