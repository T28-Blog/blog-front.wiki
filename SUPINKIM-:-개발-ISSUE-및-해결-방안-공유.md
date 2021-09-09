# 20210909 1차 배포 완료 후, 디버깅 작업 시작
### 배포 후 발생한 이슈와 해결 방안에 대해 정리하는 위키

- 배포 시 회원가입 불가능 이슈 : 

  <img width="689" alt="스크린샷 2021-09-09 오후 3 36 35" src="https://user-images.githubusercontent.com/49034615/132635301-f30d0c3b-c81f-42ad-ae89-d4044d858565.png">

  - 이유 : 
    1. 새로 받은 도메인이 firebase 허용 목록에 포함되어 있지 않음.
    2. 현재 firebase에서 호스팅 서비스를 받고 있지 않으며, firebase hosting 시 기본적으로 받는 도메인
       
       (\<App Name>-1e912.firebaseapp.com)이 기본적으로 할당 되어 있음. 이 도메인이 auth_domain으로 지정되어 있기 때문에 배포 시 회원 가입 불가.

  - firebase api 오류 공식 문서 : https://firebase.google.com/docs/auth/admin/errors
 
  - 해결 방안 : 
    1. .env 내 auth_domain 값을 AWS EC2 instance 주소로 변경 (http://13.124.113.101) : **실패**
    2. firebase authentication > 승인된 도메인 > 도메인 추가 => 새 AWS EC2 주소 추가 : **성공**