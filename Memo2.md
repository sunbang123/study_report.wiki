Hibernate: 
    insert 
    into
        user
        (email, name, password) 
    values
        (?, ?, ?)


<img width="230" alt="image" src="https://github.com/user-attachments/assets/4cee0882-a6af-4c52-8286-2394645bbc97" />

<img width="271" alt="image" src="https://github.com/user-attachments/assets/511b13df-cab5-4336-a213-e857562a324a" />



좋아요! Hibernate 로그에 따르면 `user` 테이블이 성공적으로 생성된 것을 확인할 수 있습니다. 이제 테이블이 제대로 만들어졌으니, 회원가입 요청을 통해 데이터를 저장하고 SQL 명령어를 통해 데이터가 올바르게 저장되었는지 확인해보세요.

### 1. 회원가입 API 호출
Postman이나 curl을 사용하여 회원가입 요청을 보냅니다. 예를 들어, Postman에서는 다음과 같이 요청을 보낼 수 있습니다:

- **Method**: POST
- **URL**: `http://localhost:8080/api/users/signup`
- **Headers**: `Content-Type: application/json`
- **Body (raw)**:
  ```json
  {
      "name": "John Doe",
      "email": "john.doe@example.com",
      "password": "password123"
  }
  ```

### 2. 회원가입 후 데이터 확인
회원가입 후 MySQL Workbench에서 SQL 명령어를 실행하여 데이터가 올바르게 저장되었는지 확인합니다.

```sql
USE spring_member;
SELECT * FROM user;
```

이 명령어를 실행하면 `user` 테이블에 저장된 모든 사용자 데이터를 확인할 수 있습니다. 예를 들어, 다음과 같은 결과가 나올 수 있습니다:

| id | email                | name     | password    |
|----|----------------------|----------|-------------|
| 1  | john.doe@example.com | John Doe | password123 |

이제 테이블이 잘 생성되었고 데이터가 올바르게 저장되었는지 확인할 수 있습니다. 추가적인 도움이 필요하거나 궁금한 사항이 있으면 언제든지 말씀해 주세요! 😊


<img width="401" alt="image" src="https://github.com/user-attachments/assets/73ad32a1-c307-427d-85cc-ef717bf8c1f4" />
