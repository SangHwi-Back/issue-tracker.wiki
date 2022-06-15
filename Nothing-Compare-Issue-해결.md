## 문제 상황
- 첫 리뷰 PR을 보내려고 했는데 아무것도 비교할게 없다는 에러와 함께 PR을 보낼 수 없었음.
![스크린샷 2022-06-15 오후 6 34 27](https://user-images.githubusercontent.com/80263729/173795492-0fd42617-46b7-452b-b23d-4cdb8acf35ef.png)

## 원인
- 왜 인지는 모르겠지만 branch의 연결이 끊어져있었다. 이때문에 upstream에 있는 커밋과 현재 커밋을 비교할 수 없었던 것이라 추측했다.  
![스크린샷 2022-06-15 오후 6 35 49](https://user-images.githubusercontent.com/80263729/173795762-0b76c00d-bea4-426c-80db-3352cb83f7f5.png)

## 해결
upstream 브랜치의 Initial Commit `뒤에` 우리가 작업한 commit을 옮겨야한다.
- - -
1. upstream에 있는 commit으로 이동한다.  

![스크린샷 2022-06-15 오후 6 51 09](https://user-images.githubusercontent.com/80263729/173798922-94e67aca-c37f-4185-8324-3c851f83c6fb.png)  

2. 새로운 브랜치를 만든다.  

![스크린샷 2022-06-15 오후 6 51 25](https://user-images.githubusercontent.com/80263729/173798977-c8c7e5f4-2458-4b5a-9738-2865eff06f5a.png)

3. 필요한 만큼 Cherry-pick 한다.(Confilt 처리는 덤이다.)  

![스크린샷 2022-06-15 오후 6 54 13](https://user-images.githubusercontent.com/80263729/173799590-d320c41d-2e77-44f1-8b7d-280916920390.png)

4. 정상적으로 Cherry-pick 됬다면 이제 PR을 보낼 수 있다.  

![스크린샷 2022-06-15 오후 6 55 35](https://user-images.githubusercontent.com/80263729/173799847-ae43395a-60a8-4151-9d74-a01a7828e545.png)

`주의`  
Cherry-pick한 commit들은 commit hash값이 달라지므로 완전히 다른 커밋처럼 되버린다. 이점을 유의해서 사용하자.
