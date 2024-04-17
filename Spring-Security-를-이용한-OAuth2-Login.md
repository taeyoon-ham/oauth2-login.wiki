# Concept
* [OAuth and OIDC](https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc)
* [OAuth2.0 개념과 동작원리](https://hudi.blog/oauth-2.0)
* [OpenID-OIDC 개념과 동작원리](https://hudi.blog/open-id)
* [The OAuth 2.1 Authorization Framework](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-10)
* [OIDC](https://openid.net/specs/openid-connect-core-1_0.html)

# Authorization Server, Resource Server
* [구글](https://console.cloud.google.com/)
* [카카오](https://developers.kakao.com/)
* [네이버](https://developers.naver.com/main/)

# Spring Security
* [Spring Security - OAuth2 Log in](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/index.html)
* [Sample](https://github.com/spring-projects/spring-security-samples/tree/main/servlet/spring-boot/java/oauth2/login)
* [분산환경을 위한 HttpSession with Redis](https://docs.spring.io/spring-session/reference/samples.html)
* Version
```
- Jdk : 21
- SpringBoot : 3.2.4
- Spring Security : 6.2.3
```

# Customizing
* OAuth2UserService 구현체인 DefaultOAuth2UserService 를 참고하여 client 정책에 맞게 구현하여 bean 으로 등록하면 됨.

<img width="1067" alt="OAuth2Configurer" src="https://github.com/taeyoon-ham/oauth2-login/assets/165914588/9adff108-ee5e-4ca1-8643-2b01fdc90705">
