# Introduction
Authentication of the API requests is done by the help of `Apache Shiro`. Before reading how it is implemented in the system, there should be a good understanding of the [Apache Shiro Architecture](https://shiro.apache.org/architecture.html).
All related files to Shiro can be found in `SafeeTracking-api\src\main\java\com\safee\tracking\api\ver1\shiro`.

# Shiro Components
## `ShiroFilterActivator`
The primary Shiro filter. It extends the [ShiroFilter](https://shiro.apache.org/static/1.2.6/apidocs/org/apache/shiro/web/servlet/ShiroFilter.html). It is annotatted with [@WebFilter](https://www.codejava.net/java-ee/servlet/webfilter-annotation-examples) to declare a filter in a web application for all endpoints. `ShiroFilter` must be defined with an [EnvironmentLoaderListener](https://shiro.apache.org/static/1.2.6/apidocs/org/apache/shiro/web/env/EnvironmentLoaderListener.html) which performs the necessary environment setup. This is `ShiroListener` in the system.

## `ShiroListener`
It extends the [EnvironmentLoaderListener](https://shiro.apache.org/static/1.2.5/apidocs/src-html/org/apache/shiro/web/env/EnvironmentLoaderListener.html#line.49). 
It is a bootstrap listener to startup and shutdown the web application's Shiro [WebEnvironment](https://shiro.apache.org/static/1.2.5/apidocs/org/apache/shiro/web/env/WebEnvironment.html) at `ServletContext` startup and shutdown respectively.
It implements two methods:
- `createEnvironment`: creates a web environment and set the security manager and the filter chain manager to this environment. Both of the security manager and the filter chain manager are managed with `ShiroConfiguration`
- `contextInitialized`: Initializes the Shiro WebEnvironment and binds it to the ServletContext at application startup for future reference.

## `ShiroConfiguration`
- `getSecurityManager`: produces the security manager. It sets the realms and the cache manager. The used realms are `LoginRealm` and `BearerAuthenticationRealm`.
- `getFilterChainResolver`: it produces a `FilterChainResolver` which has the filter chain manager. This manager has one filter, `SafeeAuthenticatingFilter`.

## `LoginRealm`
It implements an [AuthorizingRealm](https://shiro.apache.org/static/1.2.2/apidocs/org/apache/shiro/realm/AuthorizingRealm.html). This realm is used to handle the API login requests. It overrides the following methods:
- `supports`: checks if the received authentication token is a `WithFcmAuthenticationToken` which extends the `UsernamePasswordToken`. In short, it accepts a username/password authorization type with `fcmToken`.
- `doGetAuthenticationInfo`: accepts `AuthenticationToken` object. It just checks if the username/password match some user in the system using the `ApiService`. If the user exists, it returns the account information with the API token.

## `BearerAuthenticationRealm`
It is the same for `LoginRealm`, but this realm is used to authorize requests with Bearer authorization type, i,e,. all requests other than login.
- `supports`: checks if the received authentication token is a `BearerAuthenticationToken`.
- `doGetAuthenticationInfo`: accepts `AuthenticationToken` object. It checks if the token is valid using the `ApiService`.

## `SafeeAuthenticatingFilter`
- `isLoginRequest`: checks if the request is login request, used in the method `createToken` to get the suitable authorization token.
- `createToken`: creates either bearer or username/password with FCM token.
- `onAccessDenied`: triggered when the authentication with the passed token fails.

# Authentication Senario
1. In first, the `createToken` in `SafeeAuthenticatingFilter` is triggered. 
2. The `supports` method in `LoginRealm` is called, if it successes, `doGetAuthenticationInfo` in the same realm is called.
3. If the `LoginRealm` does not support the request, the `supports` method in `BearerAuthenticationRealm` is called. If it successes, `doGetAuthenticationInfo` in the same realm is called.
4. If the request does not pass, `onAccessDenied` will be called. Other than that, it will continue to the API resource.