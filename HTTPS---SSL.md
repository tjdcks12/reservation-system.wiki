# HTTPS / SSL
## HTTP - Hypertext Transfer Protocol
정보를 주고 받을 수 있는 protocol
문서와 문서 사이를 링크로 연결한 프로토콜

- Hypertext : 한 문서가 다른 문서로 즉시 접근할 수 있는 텍스트, 하이퍼링크로 연결된 문서들을 자유롭게 이동
- Web : 컨텐츠들이 하이퍼텍스트로 묶인 집합이라고 볼 수 있다
- Http : 프로토콜로 각 컴퓨터가 메세지를(HTML) 주고 받고는다
- Http 단점- 암호화 없이 데이터를 주고 받기 때문에 메시지 감청(MITM Attack) 가능 
              ex) 데이터 변조, 메시지 감청 등

- https
s - Over Secure Socket Layer != ssl
http보안 강화 -> https
![Alt text](https://raw.githubusercontent.com/tjdcks12/reservation-system/master/resources/img/tlslayer.png)

- https 의 s와 ssl의 차이
ssl 계층을 이용하는 Http가 https
ssl은 하나의 layer


> 물리 / 데이터링크 / 네트워크 / 트렌스포트 / 세션 / 표현 / 어플리케이션
네트워크 어세스계층 / 인터넷계층 / 전송계층 / 어플리케이션 계층


## SSL/TLS (Transport Layer Secure)
네스케이프 - ssl 발명
IETF - ssl을 TLS로 이름이 바꾸어 사용, TLS1.0은 SSL 3.0을 계승 

- SSL 디지털 인증서
	- ssl 인증서 : 클라이언트와 서버간의 통신을 제3자가 보증 해주는 전자화된 문서
	- 브라우저 서버접속 -> 서버가 브라우저에 인증서 정보 제공 -> 브라우저 접속하려한 서버가 맞는 지 확인
	- 통신 내용이 노출 방지
 	- 서버가 신뢰 할 수 있는 서버인지 판단 가능
	- 통신 내용의 악의적인 변경 방지

- 통신내용 노출 방지 
 - 암호화 복호화 , KEY를 통해 암호화 복호화
		- 대칭키 : 암호화와 복호화 하는 KEY가 동일
		- 공개키 : 대칭키는 키 유출시 의미가 없어진다
			- 비공개 키(private key) 공개 키(public key)
			- 공개키는 누구나 가져도 상관없음 
			- 공개키로 암호화 하고 비공개 키로 복호화하여 보안 유지 
			- 키 전송이 이루어지지 않기 때문에 유출 우려가 적다
                 인증서에 사용
 - 공개키와 비공개키는 쌍을 이루기 때문에 공개키가 데이터를 제공한 사람의 신원을 보장하는 역할도 수행 -> 전자 서명
 - 보안과 성능상의 이슈로 두 방식을 모두 사용 

- SSL 인증서
	- 클라이언트가 접속한 서버가 신뢰 할 수 있는 서버임을 보장 (내가 접속하려 한 서버가 맞는지)
	- ssl통신에 사용할 공개키를 클라이언트에 제공

	- ca(Certificate authority) or Root Certificate - 인증서 발급을 담당하는 기업 
 		- 인증서를 보증하는 기관들이 존재, 브라우저에 인증서를 탑제
 
사설 인증기관을 운영 가능하나 공인된 기관이 아니기 때문에 경고가 출력된다 



- ssl 인증서의 내용
	- 서비스 정보 : 발급 기관 정보, 어떤 서비스,도메인의 인증서인지  
	- 서버 측 공개키 : 공개키 내용, 공개키의 암호화 방법 
	- 인증서정보- 기관, 유효기간, 사용 도메인, 발급자, 암호화 방식 등 ssl프로토콜 정보 포함

![Alt text](https://raw.githubusercontent.com/tjdcks12/reservation-system/master/resources/img/%E1%84%8B%E1%85%B5%E1%86%AB%E1%84%8C%E1%85%B3%E1%86%BC%E1%84%87%E1%85%A1%E1%86%AE%E1%84%8C%E1%85%B5%E1%84%86%E1%85%A9%E1%86%BA%E1%84%92%E1%85%A1%E1%86%ABca.png)

https://url…. 
서버가 클라이언트에게  ssl인증서를 전송  

 ex)  
![Alt text](https://raw.githubusercontent.com/tjdcks12/reservation-system/master/resources/img/rootca.png)

- accounts.google.com에서 사용하는 인증서이며 ca인 google Internet Authority에 인증을 받았고 google internet Authority는 root Certificate인 GeoTrust에 인증을 받았다라는 의미

- 브라우저는 ca 리스트와 각 ca의 공개키를 미리 파악

- ssl인증서로 서비스 보증하는 방법
	- 웹 브라우저는 서버 접속 -> 서버는 인증서 제공 - 브라우저는 인증서 리스트와 받은 인증서 비교 확인

- 공개키 방식은 쌍을 이루기 때문에 서로 신원 보장 

- 인증기관에서 공개키와 개인키를 만들어 요청자에게만 개인키를 주고 공개키는 모든 사람에게 제공 

- 해시 함수의 특징
	- 역상 저항성 : 해시 값으로 주어진 값을 추적 불가 
	- 제2 역상 저항성 : 해시 값을 바꾸지 않으면서 입력을 변경하는것이 어렵
	- 충돌 저항성 : 같은 해시 값을 생성하는 두 개의 입력 값을 찾는 것이 어렵

- ssl의 동작방법
	- 이상적인 방법은 공개키로 통신 서버와 클라 서로 공개키 교환 
	
	- but 암호화 복호화시 비용이 많이 들기 때문에 대칭키와 공개키 혼합 사용 
		- 실제 데이터 : 대칭키 
		- 대칭키의 키 : 공개키 
		
	- 복잡도는 높아지지만 성능 향상 
	
	
## 네트워크 단계 : 악수(handshake) -> 전송 -> 세션종료 
1. 악수(handshake) : 서버, 클라 서로 상대 파악, 서버의 인증서를 클라이언트에 전송, 암호화 기법 방법 교환 
 		
	- 브라우저의 서버 접속 (Client Hello 단계)
	- 클라이언트 측에서 생성한 랜덤 데이터 전송
	- 클라이언트가 지원하는 암호화 방식 전송
			
	- 이미 ssl 핸드쉐이킹을 했다면 세션아이디을 재활용해 식별자를 서버에 전송
		
	- 서버가 Client Hello에 응답
		1. 서버 측에서 생성한 랜덤 데이터 전송
		2. 서버가 선택한 클라이언트의 암호화 방식 전송, 사용할 암호화 기법 협상
		3. 클라이언트로 인증서 전송
		4. 클라이언트는 CA발급 기관 확인, CA리스트 확인(공개키로 복호화)

	- pre master secret Key 
		- 클라이언트는 서버가 전송한 랜덤 데이터와 클라가 생성한 랜덤 데이터를 조합하여 pre master secret 키 생성, 인증서에 포함된 공개키를 이용해서 암호화 하여 서버에 전달 (공유)
		- 서버는 수신받은 pre master secret을 비공개키로 이용해 복호화
		- 서버 클라 모두 pre master secret을 master secret값으로 만든다
		- master secret은 session key를 생성(대칭키), 서버와 클라 모두 데이터를 대칭키 방식으로 암호화 한 후 주고 받는다. 
		- 핸드쉐이크 종료

2. 세션 
	- 클라이언트와 서버간 데이터를 주고 받는 단계 (대칭키 이용)
    
3. 세션종료
	- 데이터의 전송이 끝나면 SSL 통신이 끝났음을 서로에게 알려줘서 사용한 대칭키인 세션키를 폐기한다. 

	- 만약 세션키가 유출된다 해도 이미 세션이 종료된 후에는 다른 세션키를 만들어 사용하기 때문에 보안 유지 가능 

<hr/>
###참고 자료

[생활코딩 HTTPS SSL] https://opentutorials.org/course/228/4894

[네이버D2 전자서명] http://d2.naver.com/helloworld/744920






