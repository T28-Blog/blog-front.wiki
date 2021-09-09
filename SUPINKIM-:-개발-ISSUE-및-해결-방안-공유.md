# 20210909 1차 배포 완료 후, 디버깅 작업 시작
### 배포 후 발생한 이슈와 해결 방안에 대해 정리하는 위키

- 배포 시 회원가입 불가능 이슈 : 

  <img width="689" alt="스크린샷 2021-09-09 오후 3 36 35" src="https://user-images.githubusercontent.com/49034615/132635301-f30d0c3b-c81f-42ad-ae89-d4044d858565.png">

  - 이유 : 새로 받은 도메인이 firebase 허용 목록에 포함되어 있지 않음.
  - firebase api 오류 공식 문서 : https://firebase.google.com/docs/auth/admin/errors
  - 해결 방안 : 1. .env 내 auth_domain 값을 ec2 instance 주소로 변경 (http://13.124.113.101) : **실패**