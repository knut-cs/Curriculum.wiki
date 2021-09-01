# Curriculum 에 대하여..
- Curriculum은 2021년 한국교통대학교 컴퓨터공학과 커리큘럼을 설명하는 페이지를 web-skills 를 fork 하여 만들었습니다.
- 2021년 충북 오픈소스SW 커뮤니티 프로그램의 참여자 정가람, 신기원, 곽지훈이 참여하였습니다.


## 개발자를 위한 가이드라인
### 브랜치 이름 작성 예
- feat-1/initial_commit

### 커밋 컨벤션
- feat : 기능 추가 (자체 사이트 글씨 수정도 포함)
- hot-fix : 버그 수정 (작동 문제 발생 시)
- docs : 문서 추가 및 수정

### 커밋메세지 작성 예
동사를 포함하여 (첫글자 대문자) 작성해주세요.
- feat: Add initial commit (#1111)
- feat: Delete unnecessary imgs (#1111)
- hot-fix: Fix no response (#1111)
- docs: Add readme.md (#1111)

### 개발자 remote 설정
- knut-cs/Curriculum : parent(부모 레포)
- wjdrkfka3/Curriculum : origin(포크 레포)

### 저장소 가져오기 및 remote 설정
- `git clone -b develop git@github.com:knut-cs/Curriculum.git`
- `cd Curriculum`
- `git remote rename origin parent`
- `git remote add origin git@github.com:wjdrkfka3/Curriculum.git`

### 브랜치 생성 및 작업
- `git checkout -b feat-10/grade3_subject_title`
[코딩 작업]
- `git add (작업한파일들)`
- `git commit -m "feat: Add grade1 subject title (#10)"`
- `git push origin feat-10/grade3_subject_title`

### 로컬 갱신 방법
- `git pull parent develop`