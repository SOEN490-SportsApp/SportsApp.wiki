# Jwt 

```json
{
  "exp": 1736870566,
  "iat": 1736870266,
  "jti": "f208c54d-bbf9-443f-b234-146d7fc3cba5",
  "iss": "https://keycloak-dev.sportahub.app/realms/spring-microservices-security-realm",
  "aud": "account",
  "sub": "4f33cd4e-337a-4d9a-a7be-e585031ce57c",
  "typ": "Bearer",
  "azp": "spring-boot-client",
  "sid": "42dc2549-0016-476a-ac6d-71dcaa5971c5",
  "acr": "1",
  "allowed-origins": [
    "/*"
  ],
  "realm_access": {
    "roles": [
      "offline_access",
      "default-roles-spring-microservices-security-realm",
      "uma_authorization",
      "USER"
    ]
  },
  "resource_access": {
    "account": {
      "roles": [
        "manage-account",
        "manage-account-links",
        "view-profile"
      ]
    }
  },
  "scope": "email profile",
  "email_verified": true,
  "user_id": "6780459188d9c371522add47",
  "name": "Patrick Mac",
  "preferred_username": "patrickm3",
  "given_name": "Patrick",
  "family_name": "Mac",
  "email": "patrickmaceachen78@gmail.com"
}
```

### Key elements extracted from token
1. `sid`: used as the subject of the user claim in the application. referes to the user keycloak id. 
2. `user_id`: custom keycloak attributed added. refers to the id generated for a registered user from mongodb. 
3. 'roles': this is the roles attributed to the user. when talking about roles we are talking about those found in the 'realm_access' section. The important roles that will be used in authorization are: 
- `USER`: This role is automatically assigned to all users registered into keycloak. there are no specific permissions that are associated with this role. 
- `ADMIN`: This role is given to admin users. It is manually assigned through the keycloak console. With this role, a user should be able to acces all endpoints. 

# Security Configuration

```java 

@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {

    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        return KeycloakJwtAuthenticationConverter.jwtAuthenticationConverter();
    }

    @SneakyThrows
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) {
        return http
                .authorizeHttpRequests(authorizeRequests -> authorizeRequests

                        .requestMatchers(
                                "/auth/register",
                                "/auth/login",
                                "/auth/refresh",
                                "/auth/reset-password",
                                "/swagger-ui.html",
                                "/api-docs",
                                "/api-docs/**",
                                "/swagger-ui/**",
                                "/webjars/**")
                        .permitAll()
                        .anyRequest().authenticated())
                .csrf(AbstractHttpConfigurer::disable)
                .oauth2Login(Customizer.withDefaults())
                .oauth2ResourceServer(oauth2 -> oauth2
                        .jwt(jwt -> jwt
                                .jwtAuthenticationConverter(
                                        jwtAuthenticationConverter())))
                .build();
    }
}

```

## Key elements of the `SecurityConfig`:
1. 