
## CORS란?
### CORS가 등장하게 된 배경
* 최근에는 정보를 제공하는 사이트에서 데이터를 가져온 후 이를 재사용하여 서비스를 창출하는 매쉬업 형태의 사이트가 많이 만들어지고 있는데 이는 XHR의 SOP(Same Origin Policy) 원칙때문에 큰 장애가 되었다.
<br><br>
SOP은 현재 브라우저에 보여지는 HTML을 내려준 웹 서버에게만 AJAX요청을 보낼수 있다는 것을 의미한다.
<br><br> 
개발자들은 개발하고자 하는 서비스를 구현하기 위해 SOP을 우회하는 JSONP, IFRAME IO, CrossDomainProxy등을 고안했지만, 보안성이 취약하다거나 동기호출이 안되거나 주고받는 데이터 형식이 제한되거나 하는 문제를 겪었다.
<br><br>
* 개발자의 요구사항에 의해 W3C는 크로스도메인간에 AJAX요청을 주고받는 방법을 표준화 했는데, 이것이 CORS다.
<br><br>
CORS는 요청을 받은 웹서버가 허락하면 크로스도메인이라도 AJAX로 통신할 수 있다. 라는 정책이다. 
<br><br>
* CORS에서는 기존 XHR에 없던 Origin 헤더가 포함된다. Origin 헤더는 COR를 발생시킨 도메인의 정보를 포함하고, 해당 요청을 받은 다른 도메인 측에서 출처를 확인하기 위한 용도로 사용된다.
![](https://raw.githubusercontent.com/tjdcks12/reservation-system/master/resources/img/CORS%20Origin%ED%97%A4%EB%8D%94.PNG)
<br><br>
* Access-Control-Allow-Origin 헤더
	* COR를 발생시킨 브라우저 입장에서 보았을때 COR를 받는 도메인 측에서 전달된 응답의 허용여부는 응답에 포함된 AccessControlAllowOrigin 헤더값에 의존한다.
![](https://raw.githubusercontent.com/tjdcks12/reservation-system/master/resources/img/CORS%20ControlAllowOrigin%20%ED%97%A4%EB%8D%94.PNG)
<br><br>
* withCredentials 속성
	* COR는 기본적으로 쿠키정보가 포함되지 않지만, XHR객체가 제공하는 withCredentials 속성을 사용하면 쿠키정보가 포함된 COR을 발생시킬 수 있다.
	* 쿠키정보가 포함된 COR에 대한 응답에는 Access-Control-Allow-Credentials: true 헤더가 포함되어있어야 브라우저가 받아들인다.
## 보안적 문제점

![](https://raw.githubusercontent.com/tjdcks12/reservation-system/master/resources/img/CORS%EC%9D%B4%EC%9A%A9%20CSRF%EA%B3%B5%EA%B2%A9.PNG)

## 대응법
* COR을 받아들이는 사이트에서는 필요하지 않다면 "Access-Control-Allow-Origin : * " 혹은 "Access-Control-Allow-Credential : true "와 같은 코드패턴을 사용하지 않아야 한다.

### 의문점
* CORS를 이용한 CSRF 공격에 대한 보안 방법으로 Access-Control-Allow-Origin : * 을 사용하지 않아야한다. Access-Control-Allow-Credential : true 패턴을 사용하지 말아야 한다. 라는 인터넷 자료를 보았는데, 
<br><br>
XSS를 통한 악성 스크립트가 작성될수 있다는 전제에서 저러한 예방법은 무의미 한 것이 아닌가 하는 생각이 들었다.
<br><br>
위의 이미지를 예로들어서, 
foo.com에 XSS에 의해 악성 스크립트가 실행되었다고 했을때, other.com에는 Access-Control-Allow-Origin : foo.com 이 등록되었을텐데, 이 시점에서 other.com은 공격자의 요청인지 희생자의 요청인지 구분할 방법은 없을텐데..?


<br><br><br>
### [MDN CORS](https://developer.mozilla.org/ko/docs/Web/HTTP/Access_control_CORS)