code-review/post 프로젝트에 본인의 merge request가 close가 된 이후의 과정을 다룹니다.

1. 작업 브랜치 삭제

   ```shell
   # git switch {본인 영문 이름}
   $ git switch jinminkyu
   
   # git branch -D {삭제할 브랜치}
   $ git branch -D step1
   ```

   

2. merge한 code-review 저장소와 동기화하기 위해 code-review 저장소 추가(최소 한번만)

   ```shell
   # git remote add {저장소 별칭} {저장소 URL}
   $ git remote add upstream https://gitlab.acego.net/code-review/post.git
   
   # remote 저장소 확인
   $ git remote -v
   origin 					https://gitlab.acego.net/jinminkyu/post.git (fetch)
   origin  				https://gitlab.acego.net/jinminkyu/post.git (push)
   upstream        https://gitlab.acego.net/code-review/post.git (fetch)
   upstream        https://gitlab.acego.net/code-review/post.git (push)
   
   ```

3. code-review 저장소에서 자기 브랜치 가져오기(갱신하기)

   > 앞 단계의 `remote add` 명령은 로컬 PC에서 code-review 저장소에 접근할 수 있도록 이름을 부여한 것입니다.
   > 앞 단계의 예제는 upstream이라는 이름을 부여했습니다.

   ```shell
   # git fetch {code-review 별칭} {본인 영문 이름}
   $ git fetch upstream jinminkyu
   
   # 브랜치 확인
   $ git branch -a
   * jinminkyu
     remotes/origin/jinminkyu
     remotes/upstream/jinminkyu
     
   # git switch {본인 영문 이름}
   $ git switch jinminkyu
   
   # code-review 저장소 브랜치와 동기화
   $ git rebase upstream/jinminkyu
   ```

4. 새로운 미션을 진행하기 위한 브랜치 생성

   ```shell
   # git switch {본인 영문 이름}
   $ git switch jinminkyu
   
   # 브랜치 생성
   $ git switch -c step2
   ```

5. 코드 구현 -> 코드 리뷰 요청 -> 피드백 및 코드 반영 순서로 다시 진행하면 됩니다.

