# hw1-helloMVC 과제 보고서

먼저 주신 파일을 바탕으로 하여 과제를 완성했습니다.

그래서 제가 구현했던 부분은 Register에 관련한 부분이었습니다.

그에 따라 Register에 관련된 소스코드와 기존에 주셨던 로그인에 관련된 소스코드 부분을 Commit하였습니다.

## 1.register에 관련한 JSP부분

[registerForm.jsp](https://github.com/II7-code/hw1-helloMVC/blob/master/WebContent/view/registerForm.jsp)

[registerFail.jsp](https://github.com/II7-code/hw1-helloMVC/blob/master/WebContent/view/registerFail.jsp)

[registerSuccess.jsp](https://github.com/II7-code/hw1-helloMVC/blob/master/WebContent/view/registerSuccess.jsp)
 
이 세부분을 구현했으며 registerForm에선 회원 등록에 대한 정보를 받는데 form형식은 기존에 주셨던 loginForm.jsp에서 형식을 따와서 회원가입에 필요한 정보들(아이디, 비밀번호, 이름, 성별, 이메일)등을 추가해주고 각각에 구분할 수 있는 적절한 name을 지어주었습니다. 그 중 성별은 input type을 radio로 설정하여 값을 받았습니다.

registerFail 부분은 과제에서 요한 부분은 아니었으나 제가 임의로 ID가 중복되면 생성이 되는 경우를 만들면 안될 것 같아서 같은 ID를 입력했을 시에는 회원 등록을 실패하고 이 페이지로 가기 위해서 만들었습니다.

registerSuccess 는 등록 성공시에 후에 설명할 DoRegister.java에서 정보를 넘겨주는 곳으로 customer에 대해서 제가 입력한 정보를 JSP EL을 통해서 표현하였습니다.

## 2.register에 관련한 JAVA부분

[DoRegister.java](https://github.com/II7-code/hw1-helloMVC/blob/master/src/controller/DoRegister.java)

먼저 registerForm에서 Post방식으로 정보를 넘겼기에 doPost에서 구현을 하였습니다. 입력한 각 정보를 받은 뒤 싱글턴으로 생성되어있는 instance를 service에 받아와서 이제 addCustomer로 구현을 하면 됐습니다.

근데 이 때 중복 ID를 회원으로 만들면 안될 것 같았기에 먼저 findCustomer(id)를 활용하여 같은 이름의 계정이 있는지를 검사하였습니다. 또한 CustomerService.java에 있는 findCustomer()가 소문자로 변환해서 검사하는데 이러면 대문자로 작성한 ID가 로그인하는데 에러가 나기에 LowerCase()를 제거하였습니다.

이렇게 해서 ID를 검사해서 중복 ID가 없으면 customer = new Customer(id,password,name,gender,email);로 새로이 회원 객체를 생성한 뒤 service.addCustomer(customer);로 회원 목록에 넣어주었습니다.
반대로 중복 ID가 있다면 customer =null;을 하였습니다.

그 뒤 page로 다시 정보를 넘길 때 
customer가 null이면 id의 정보만 같이 넘겨서 이 id는 중복이다라는 걸 보여주면서 registerFail 페이지로 넘겼습니다.
customer의 정보가 있다면 정상적으로 회원 등록이 되었다는 뜻이므로 customer의 객체도 setAttribute로 함께registerSuccess.jsp 의 페이지로 정보를 넘겼습니다.


## 최종 보고

이렇게 해서 Register부분의 구현을 끝냈고 실제로 서버를 돌려보면서 제대로 회원이 등록되면 등록 성공 페이지로 가서 회원의 정보가 출력되는 것과 또 같은 ID로 로그인을 시도하면 실패 페이지로 가는 것 그리고 마지막으로 그 ID로 로그인을 시도하면 제대로 로그인되어 정보가 출력되는 것을 확인하였습니다.

//사진은 링크 첨부밖에 없어서 실행 모습을 따로 첨부는 못하였습니다.
