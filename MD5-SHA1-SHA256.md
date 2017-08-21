
# MD5/SHA1/SHA256
- 단방향 해시 알고리즘
- 주로 메시지 인증, 무결성 체크에 사용

## MD5
- 입력: 512bit 블럭의 배수
	- 무조건 패딩을 적용하며 결과는 512의 배수  
- 출력: 128bit
	- 결과로 얻은 word 4개를 이어 붙여 하나의 출력 생성 
	- message digest

## SHA
- sha1
	- 입력: 512bit 블럭의 배수 
	- 출력: 160bit  
- sha2 (SHA256, SHA512 등)
	- 입력: 512bit 블럭의 배수
	- 출력: 256, 512 등 

### 해시 함수를 이용한 암호화의 문제점
- Brute force attack
	
- Rainbow attack
	- Rainbow table을 통해 미리 계산된 값을 가지고 공격
- Collision attack
	- collision resistance가 낮은 알고리즘은 충돌을 찾기 쉽다는 점을 통해 공격
- Preimage attack
	- 해시값을 통해 원본 데이터를 유추할 수 있는지 여부
	- md5도 거의 불가능
	- 개인이 만든 해시 함수는 preimage attack에 취약할 수 있다

## 해결법
- salt
	- message digest시 문자열을 추가
- Key Stretching
	- message digest를 여러 함수를 여러번 적용
- salt + key stretching
- Adaptive Key Derivation Function
	- salt + key stretching + 입력값 추가
	- PBKDF2
	- bcrypt
	- scrypt 
   	


### 패딩 
- 블록 암호화 알고리즘 중 암호 입력이 블록 크기의 정확한 배수가 되어야 하는 알고리즘이 있으며 이때 입력이 짧으면 패딩 데이터를 추가하여 길이를 맞춘다.

## 참고
[패스워드 보안] http://www.codeok.net/%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%20%EB%B3%B4%EC%95%88%EC%9D%98%20%EA%B8%B0%EC%88%A0

[패스워드 저장 naver D2] http://d2.naver.com/helloworld/318732

[md5] http://blog.naver.com/kimsumin75/20056897254

[sha1] http://blog.naver.com/kimsumin75/20071288674

