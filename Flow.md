# Flow
* Configuration
```java

	@Bean
	public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
		http
			.authorizeHttpRequests(authorize -> authorize
				.requestMatchers("/api/**").authenticated()
				.requestMatchers("/**").permitAll()
			)
			.formLogin(withDefaults())
			.oauth2Login(withDefaults());

		return http.build();
	}
```
* 위와 같이 설정을 하게 되면 다음 2개의 Filter 가 추가된다.
  - OAuth2AuthorizationRequestRedirectFilter
  - OAuth2LoginAuthenticationFilter

## OAuth2AuthorizationRequestRedirectFilter
* 기본 객체로 등록 된 **DefaultOAuth2AuthorizationRequestResolver** 에 의해 요청 들어온 uri 가 `/oauth2/authorization/*` (기본값) 이면 redirect 함.
* 인가 요청정보를 **HttpSessionOAuth2AuthorizationRequestRepository** 에 저장시킴

## OAuth2LoginAuthenticationFilter
* request parameter 에서 code, error, state 를 획득하고, **HttpSessionOAuth2AuthorizationRequestRepository** 에서 인가 요청했던 세션인지 확인.

### OAuth2AuthorizationCodeAuthenticationProvider
* accessToken 요청하고 응답받음.

### OAuth2LoginAuthenticationProvider
* accessToken 을 DefaultOAuth2UserService 로 전송
* DefaultOAuth2UserService 에서 userInfo 조회하고 비즈니스 로직 처리.

### OidcAuthorizationCodeAuthenticationProvider (OIDC가 제공될 경우)
* accessToken, id_token 을 응답받음.
* OidcUserService 에서 id_token을 parsing 하여 userInfo 셋팅하고 비즈니스 로직 처리


# Customizing
* OAuth2UserService 구현체인 **DefaultOAuth2UserService**, **OidcUserService** 를 참고하여 client 정책에 맞게 구현하여 bean 으로 등록하면 됨.

<img width="1067" alt="OAuth2Configurer" src="https://github.com/taeyoon-ham/oauth2-login/assets/165914588/9adff108-ee5e-4ca1-8643-2b01fdc90705">
