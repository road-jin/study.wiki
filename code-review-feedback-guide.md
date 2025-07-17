1. https://gitlab.acego.net/code-review/post 접속

2. Code > Merge request > 본인이 생성한 Merge request 클릭

3. 리뷰어의 코멘트가 답글 달기

   1. 해당 코멘트의 Reploy 클릭

   ![image-20250713150034885](https://raw.githubusercontent.com/road-jin/imagebox/main/images/image-20250713150034885.png)

   2. 내용 작성 후 Add comment now 클릭

      ![image-20250713150348583](https://raw.githubusercontent.com/road-jin/imagebox/main/images/image-20250713150348583.png)

   3. 피드백 반영하기

      ```shell
      # 피드백 코드 작성 후 local 저장소 저장
      $ git switch step1
      $ git add .
      $ git commit -m "메시지"
      
      # 본인 원격 저장소 저장
      $ git push origin step1
      ```

      