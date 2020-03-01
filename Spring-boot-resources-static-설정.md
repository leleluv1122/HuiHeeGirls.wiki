## Spring boot resources 설정
 스프링부트에서 img, css, js 파일들을 정적파일인 ../src/main/resources/static 파일에 저장한다.
 이때 security를 사용하고 있다면 사진은 엑박이 뜨게 된다.
 securityconfig 파일을 수정해야한다.
```java
@Override
    protected void configure(HttpSecurity http) throws Exception
    {
        http.authorizeRequests() //권한 설정 시작    /   앞>>>>뒤 - 우선순위
        .antMatchers("/", "/images/**", "/resources/**", "/resources/images/**")    
        	.permitAll()
      ... 다른 permit/login 설정
```
 이렇게 설정해 놓아야 이미지 파일이 login을 하지 않아도 정상적으로 뜨게된다. !