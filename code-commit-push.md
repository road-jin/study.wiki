1. 기능 구현을 위한 브랜치 생성

   ```shell
   # 프로젝트 폴더 이동
   $ cd post
   
   # git switch {본인 영문 이름}
   $ git switch jinminkyu

   # git switch -c {각 단계 브랜치 이름}
   $ git switch -c step1
   ```

2. 기능 구현 후 본인 원격 저장소에 올리기

   ```shell
   # 변경된 파일 확인
   $ git status 
   
   # 변경된 전체 파일을 한번에 반영
   $ git add -A
   
   # 작업한 내용을 메세지에 기록(local 저장소에 반영)
   $ git commit -m "메세지"
   ```

   > local에서 commit 명령을 실행하면 local 저장소에만 반영되고, remote gitlab.acego.net에는 반영되지 않습니다.

   ```shell
   # git push origin 브랜치 이름
   $ git push origin step1
   ```

