# 커밋 컨벤션
- feat : 기능 추가 (자체 사이트 글씨 수정도 포함)
- hot-fix : 버그 수정 (작동 문제 발생 시)
- docs : 문서 추가 및 수정

# 커밋메세지 작성 예
- feat: Add initial commit
- feat: Add initial commit (#1111)

# 브랜치 이름 작성 예
- feat-1/initial_commit

# 개발자 remote 설정
- knut-cs/Curriculum : parent(부모 레포)
- wjdrkfka3/Curriculum : origin(포크 레포)

# 저장소 가져오기 및 remote 설정
- `git clone -b develop git@github.com:knut-cs/Curriculum.git`
- `cd Curriculum`
- `git remote rename origin parent`
- `git remote add origin git@github.com:wjdrkfka3/Curriculum.git`

# 브랜치 생성 및 작업
- `git checkout -b feat-10/grade3_subject_title`
[코딩 작업]
- `git add (작업한파일들)`
- `git commit -m "feat: Add grade1 subject title (#10)"`
- `git push origin feat-10/grade3_subject_title`

# 로컬 갱신 방법
- `git pull parent develop`