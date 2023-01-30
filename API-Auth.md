# Introduction

APIs are authorized by a Role and Conditions or one of them. The role of the user tells if he can access an API or not, and the condition tells if he can access the assets that might be requested in the request. For example, an API retrieves info about a vehicle its id is passed in the request body. This API is authorized for a company admin only if he owns the vehicle -> `ROLE=COMPANY_ADMIN & CONDITION=OWNS_VEHICLE`
The API can be authorized for multiple roles, but one of them can match the user role as a user can have only one role. And it can test multiple conditions, like owning a vehicle and/or a device.

# Solution

The solution is to intercept the request with `ContainerRequestFilter`, a `JAX-RS` interface. We create `AuthorizationFilter` that implements `ContainerRequestFilter`. We need this filter to test the requests for the roles and conditions. If the tests pass, the request continues to the API resource methods. If it does not, the request will be aborted.

![JEE7_JAXRS_filter](https://user-images.githubusercontent.com/30390152/215412071-13f62ca0-4c16-4ca3-9d50-3508942c4ab1.png)

To assign the interceptor to a resource method, we need to use a name binding annotation using the [@NameBinding](https://docs.oracle.com/javaee/7/api/javax/ws/rs/NameBinding.html) annotation. This annotation is used as meta annotation for other implemented annotations that are applied to the resource methods. So, we define annotation `@Authorization` which is a name binding annotation as it is annotated with `@NameBinding`. Now, the `@Authorization` annotation can be used to bind filters and interceptor to endpoints.

In short, we need a filter to intercept and filter the requests (`AuthorizationFilter`), a resource method that will be filtered, and a name binding annotation to bind the filter with the resource method (`@Authorization`).

## `@Authorization`
This annotation is defined as following:
```java
@NameBinding
@Retention(RUNTIME)
@Target({TYPE, METHOD})
public @interface Authorization {
    AuthorizationRule[] rules() default {};
}
```
- `@NameBinding`: Makes the @Authorization a name binding annotation.
- `@Retention(RUNTIME)`: As authorization is evaluated at runtime, we declare it runtime.
- `@Target({TYPE, METHOD})`: We are targeting API resource methods.
- `rules`: A list of `AuthorizationRule`, Another annotation defines the rules that should be applied in the filter.

## `@AuthorizationRule`
```java
@Retention(RUNTIME)
@Target({TYPE, METHOD})
public @interface AuthorizationRule {
    AuthorizationRole[] roles() default {};
    AuthorizationConditionExpression condition() default @AuthorizationConditionExpression();
}
```
- `roles`: A list of roles that the user should have one of them. `AuthorizationRole` is an Enum defines the roles that should be tested in the filter.
- `condition`: The condition expression that should be tested by the filter. It can be a simple condition like `OWNS_VEHICLE`, or more complex one, like: `OWNS_VEHICLE AND (OWNS_DRIVER OR OWNS_DEVICE)`.

## `AuthorizationRole`
An Enum defines the roles that can request the APIs. It has a method `doesRoleMatchAccountType:boolean` that is overridden by every role to check the matching between the role of the user that is calling the API and the required role. All current roles can be checked using their types, except for `System` accounts as they are checked using the flag `systemAccount`.
```java
public enum AuthorizationRole {
    NONE {
        @Override
        public boolean doesRoleMatchAccountType(AccountDto accountDto) {
            return true;
        }
    },
    CLIENT {
        @Override
        public boolean doesRoleMatchAccountType(AccountDto accountDto) {
            return accountDto != null && accountDto.getType().compareTo(AccountTypes.CLIENT) == 0;
        }
    },
    COMPANY {
        @Override
        public boolean doesRoleMatchAccountType(AccountDto accountDto) {
            return accountDto != null && accountDto.getType().compareTo(AccountTypes.COMPANY) == 0;
        }
    },
    PARTNER {
        @Override
        public boolean doesRoleMatchAccountType(AccountDto accountDto) {
            return accountDto != null && accountDto.getType().compareTo(AccountTypes.PARTNER) == 0;
        }
    },
    ADMIN {
        @Override
        public boolean doesRoleMatchAccountType(AccountDto accountDto) {
            return accountDto != null && accountDto.getType().compareTo(AccountTypes.ADMIN) == 0;
        }
    },
    DRIVER {
        @Override
        public boolean doesRoleMatchAccountType(AccountDto accountDto) {
            return accountDto != null && accountDto.getType().compareTo(AccountTypes.DRIVER) == 0;
        }
    },
    SYSTEM {
        @Override
        public boolean doesRoleMatchAccountType(AccountDto accountDto) {
            return accountDto != null && accountDto.isSystemAccount();
        }
    };
    
    public abstract boolean doesRoleMatchAccountType(AccountDto accountDto);
}

```
