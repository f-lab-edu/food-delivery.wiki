## 용어 정리
Member = 고객
Owner = 사장님
회원 = 고객, 사장님

## 공통
- 로그인이 필요한 서비스에 비로그인상태로 접근시 401(UNAUTHRIZED) 코드 반환
- 필수입력데이터에 NULL값을 입력시 400(BAD REQUEST) 반환

## 고객 스키마
![image](https://user-images.githubusercontent.com/46917538/70114489-f4268e00-169f-11ea-9df0-2484497467c2.png)


## 0. 고객 회원가입

![06_회원가입](https://user-images.githubusercontent.com/46917538/70114405-bcb7e180-169f-11ea-9e5e-b4615500c9e4.png)
<br>
**입력 데이터**<br>
필수 입력 데이터
- id
- password
- name
- tel
- mail
- addressCode - 주소 DB의 PK
- adddressDetail
<br>
자동 입력 데이터
- createdAt
- updatedAt
- Status
<br><br>

데이터 입력 예
`{
	"id":"yyy9942",
	"password":"password",
	"name":"배달이",
	"tel":"010-1234-1121",
	"mail" : "yyy9942@naver.com",
	"addressCode" : "3023010100102010026017456",
	"addressDetail" : "205호"
}`

url :(POST) http://localhost/members/<br>
성공시 상태값 : 201(CREATED)<br>
실패(아이디 중복) 상태값 : 409(CONFLICT)<br>
실패(NULL값 존재) 상태값 : 400(BAD REQUEST)<br>

## 1. 로그인
![05_로그인](https://user-images.githubusercontent.com/46917538/70115052-d8bc8280-16a1-11ea-812d-80d9efda31c5.png)
<br>
비밀번호에 `SHA256` 단방향 암호화가 적용되어 있음<br>

**입력 데이터**<br>
필수 입력 데이터
- id
- password

url :(POST) http://localhost/members/login<br><br>

성공시 상태값 : 200(OK)<br>
성공시 body : 회원 정보<br>
실패시 상태값 : 401(UNAUTHORIZED)<br>

데이터 입력 예 : `{
    "id": "yyy9942",
    "password": "password"
}`

## 2. 내 정보 조회
![07_내 정보 수정](https://user-images.githubusercontent.com/46917538/70115103-07d2f400-16a2-11ea-8f8a-a7bdb9d24928.png)
<br>
로그인이 되어있을 때만 조회가 가능<br>

url :(GET) http://localhost/members/myInfo<br>
성공시 상태값 : 200(OK)<br>
성공시 body : 회원 개인정보(password를 제외한 모두)<br>



## 3. 내 주소 수정
<br>
로그인이 되어있을 때만 수정이 가능<br>
**입력 데이터**<br>
필수 입력 데이터<br>
- addressCode
- addressDetail
<br>
url :(PATCH) http://localhost/members/address<br><br>
성공시 상태값 : 200(OK)<br>

## 4. 내 비밀번호 수정
<br>
로그인이 되어있을 때만 수정이 가능<br>
**입력 데이터**<br>
필수 입력 데이터
- passwordBeforeChanged
- passwordAfterChangerd

url :(PATCH) http://localhost/members/password<br>
성공시 상태값 : 200(OK)<br>
실패시(변경 전 비밀번호 불일치) 상태값 : 400(BAD REQUEST)<br>

## 5. 로그아웃
<br>
로그인이 되어있을 때만 로그아웃이 가능<br>
url :(GET) http://localhost/members/logout<br>
성공시 상태값 : 200(OK)