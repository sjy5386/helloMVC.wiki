# helloMVC
## Register
1. registerForm을 통해 정보를 입력 받는다.
2. 입력 받은 값을 DoRegister 서블릿에 post 방식으로 값을 전달한다.
3. DoRegister 서블릿에서 파라미터를 받아 온다.
4. 받아 온 값을 기반으로 Customer 인스턴스를 만든다.
5. CustomerService의 인스턴스를 가져온다.
6. CustomerService의 인스턴스의 addCustomer 메서드를 이용해 Customer 인스턴스를 추가한다.
7. 완료되면 registerSuccess로 페이지를 이동시킨다.
### DoRegister.java
- 회원가입 처리 controller
### registerForm.jsp
- 회원가입 정보 입력 폼 view
### registerSuccess.jsp
- 회원가입 완료 시 나타나는 view
## Customer
### Customer.java
- 사용자 계정 class
### CustomerService.java
로그인, 회원가입 사용자 계정을 관리하는 class
