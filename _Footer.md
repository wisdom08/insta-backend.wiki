-[문제] 
스프링 시큐리티 부분 코드 서버에 적용하니 "localhost:8080/swagger-ui/"가 접속안됨




-[원인]
Websecurityconfig에서 스웨거와 관련된 주소를 인증 허용해야함




-[해결]
application.yaml에 
spring.mvc.pathmatch.matching-strategy=ant_path_matcher 추가

![image](https://user-images.githubusercontent.com/108056051/186625689-f3ed67a8-c86f-46a3-a3ee-d55431e20220.png)
스웨거 2.0버젼 관련된 주소 허용
