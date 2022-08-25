**[문제]**
스프링 시큐리티 부분 코드 서버에 적용하니 "localhost:8080/swagger-ui/"가 접속안됨




**[원인]**
Websecurityconfig에서 스웨거와 관련된 주소를 인증 허용하지 않았음
build.gradle에서 스웨거 관련 적용 추가하지 않음.




**[해결]**
- application.yaml에 
  spring.mvc.pathmatch.matching-strategy=ant_path_matcher 추가

- build.gradle에  
  implementation 'io.springfox:springfox-boot-starter:3.0.0'
  implementation 'io.springfox:springfox-swagger-ui:3.0.0'
  추가

- Websecurityconfig에 스웨거 2.0버젼 관련된 주소 허용

 ![image](https://user-images.githubusercontent.com/108056051/186625689-f3ed67a8-c86f-46a3-a3ee-d55431e20220.png)
