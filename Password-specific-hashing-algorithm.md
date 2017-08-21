# Password specific hashing algorithm: Argon2, PBKDF2, scrypt or bcrypt

## PBKDF2
- 해시함수의 컨테이너
- 검증된 SHA함수를 사용
- DIGEST = PBKDF2(PRF, Password, Salt, c, DLen) 
	- PRF: 난수(예: HMAC)
	- Password: 패스워드
	- Salt: 암호학 솔트
	- c: 원하는 iteration 반복 수
	- DLen: 원하는 다이제스트 길이

## bcrypt
- String hashed = BCrypt.hashpw(password, BCrypt.gensalt(11));
- work factor에 따라 hash digest를 생성하기 위한 처리 과정을 정할 수 있다. (gensalt)
- BCrypt.checkpw(candidate, hashed) // return true / false
- 입력값이 72 bytes character

## scrypt
- 다이제스트를 생성할 때 메모리 오버헤드를 갖도록 설계
- brute-force attack 시도시 병렬화가 여렵
- DIGEST = scrypt(Password, Salt, N, r, p, DLen) 
	-	Password: 패스워드
	-	Salt: 암호학 솔트
	-	N: CPU 비용
	-	r: 메모리 비용
	-	p: 병렬화(parallelization)
	-	DLen: 원하는 다이제스트 길이
	
## Argon2



## 참고
[패스워드 보안] http://www.codeok.net/%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%20%EB%B3%B4%EC%95%88%EC%9D%98%20%EA%B8%B0%EC%88%A0

[패스워드 naver D2] http://d2.naver.com/helloworld/318732

