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
An Enum defines the roles that can request the APIs. It has a method `doesRoleMatchAccountType:boolean` that is overridden by every role to check the match between the role of the user that is calling the API and the required role. All current roles can be checked using their types, except for `System` accounts as they are checked using the flag `systemAccount`.

## `@AuthorizationConditionExpression`
```java
@Retention(RUNTIME)
@Target({TYPE, METHOD}) // This annotation specifies where this annotation can be used - in this case, on methods.
public @interface AuthorizationConditionExpression {
    AuthorizationConditionNode node() default @AuthorizationConditionNode();
    AuthorizationConditionSubExpression[] subExpressions() default {};
}
```
An annotation defines the root of expressions tree. A simple expression with one condition has one node. So, we need to create a tree where every node other than the root is a sub-expression. **A good solution would be having all nodes to be of type `AuthorizationConditionExpression` where every `AuthorizationConditionExpression` has a list of `AuthorizationConditionExpression`, but cyclic annotations are not allowed.** The implemented solution is the following, a `AuthorizationConditionExpression` has a node a list of sub-expressions. Every node is either a pointer node to another sub-expression, or a leaf holding the condition rule and the variable that the rule should be applied on. Every sub-expression represents a root of a sub-tree, holding an id, a logical operator, and a list of nodes. The branches of every sub-tree are evaluated by only one logical operator. So, if we have the following expression `A AND B OR C`, the expression tree should have 2 sub-trees, the first holds the nodes `A` and `B` with the Operator `AND`. Let's give this expression the id `2`. Another sub-tree should hold the sub-tree with the id `2` as a node, and a node `C` with the operator `OR`. Let's give this sub-expression the id `1`. The node of the root of this tree will have the sub-expression id pointing to the sub-expression `2`. Here is a the result:

![Untitled Diagram drawio](https://user-images.githubusercontent.com/30390152/215454237-211bc94c-a60a-4220-9fd1-b34a94d52788.png)

This figure shows how we should think of the expression tree, but in fact, it is just a list of sub-expression where every one points to another.

## `@AuthorizationConditionNode`
```java
@Retention(RUNTIME)
public @interface AuthorizationConditionNode {
    String subExpressionId() default "";
    AuthorizationConditionRule conditionRule() default AuthorizationConditionRule.NONE;
    String variable() default ""; // path variable or body key
}
```
As mentioned before, every node is either a pointer to the child sub-expression, or a leaf of the condition tree.
- `subExpressionId` Tells what type a node is. If `subExpressionId` holds a value then it is a pointer. Otherwise, it is a leaf.
- `conditionRule` An Enum variable holds the rule that should be tested in the filter.
- `variable` The name of the variable that is passed in the request and we want to test its values. 
If we are passing `vehicleId` in the body of a post request and we want to test if the user owns the vehicle, then the rule should be `OWNS_VEHICLE_BY_ID` and the variable should be `vehicleId`.