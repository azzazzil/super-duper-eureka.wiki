# Introduction

APIs Data Limiting is implemented to limit the retrieved data of some APIs of the are authorized by a Role and Conditions or one of them. The role of the user tells if he can access an API or not, and the condition tells if he can access the assets that might be requested in the request. For example, an API retrieves info about a vehicle its id is passed in the request body. This API is authorized for a company admin only if he owns the vehicle -> `ROLE=COMPANY_ADMIN & CONDITION=OWNS_VEHICLE`
The API can be authorized for multiple roles, but one of them can match the user role as a user can have only one role. And it can test multiple conditions, like owning a vehicle and/or a device.

# Solution

The solution is to intercept the request with `ContainerRequestFilter`, a `JAX-RS` interface. We create `AuthorizationFilter` that implements `ContainerRequestFilter`. We need this filter to test the requests for the roles and conditions. If the tests pass, the request continues to the API resource methods. If it does not, the request will be aborted.

![JEE7_JAXRS_filter](https://user-images.githubusercontent.com/93862523/215708851-a3184a04-ec72-470a-921c-68a8cde79369.png)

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

![Untitled Diagram drawio](https://user-images.githubusercontent.com/93862523/215708907-967116d5-8785-4d8a-b73a-991a0e9b51e0.png)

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
- `conditionRule` An Enum variable of type `AuthorizationConditionRule` holds the rule that should be tested in the filter.
- `variable` The name of the variable that is passed in the request and we want to test its values. 
If we are passing `vehicleId` in the body of a post request and we want to test if the user owns the vehicle, then the rule should be `OWNS_VEHICLE_BY_ID` and the variable should be `vehicleId`.

## `AuthorizationConditionRule`
An Enum having the rules that should be applied in the filter on some variable to test its values.
```java
public enum AuthorizationConditionRule {
    NONE,
    OWNS_VEHICLE_BY_ID,
    OWNS_VEHICLE_BY_UUID,
    OWNS_DEVICE_BY_ID,
    OWNS_DEVICE_BY_IMEI,
    OWNS_DRIVER_BY_ID;
}
```
## `@AuthorizationConditionSubExpression`
```java
@Retention(RUNTIME)
public @interface AuthorizationConditionSubExpression {
    String id();
    LogicalOperator operator();
    AuthorizationConditionNode[] nodes();
}
```
Every sub-expression is a node in the tree. 
- `id` The id of the sub-expression.
- `operator` The logical operator that joins all the nodes of the sub-expression.
- `nodes` A list of `AuthorizationConditionNode`.
As mentioned before, if we have some expression `A AND B AND C`, this can be represented with one sub-expression as it has only one operator. But if it is `A AND B OR C`, this needs more sub-expressions as it has two different operators.

## `LogicalOperator`
Enum data type to join the sub-expressions.
```java
public enum LogicalOperator {
    OR,
    AND
}
```

# `@Authorization` Examples
As mentioned before, `@Authorization` has a list of `@AuthorizationRule`. So, when adding an authorization annotation to a resource method, we need to decide if we need one rule or more. This can be decided by the requirements. For instance, if an API is authorized for (either a company account or an admin account) that own a vehicle, this needs one rule, but if we want to authorize an API for a company account that owns the vehicle or a system account (with no condition), this needs two rules.
**IMPORTANT: rules are evaluated with OR operator, i.e., when one rule (role and condition) pass the tests, the API is authorized for the account.**
Let's start with a simple example. We want to authorize an API for a system account only, this is only a role with no condition:
```java
@Authorization(
    rules = {
        @AuthorizationRule(
            roles = AuthorizationRole.SYSTEM
        )
    }
)
```
Another simple one is an company admin account that owns the vehicle. The vehicle id is passed with the name `vehicleId`. Here we can see that there is only one condition. So, the condition expression tree contains only the root with a node of type leaf.
```java
@Authorization(
    rules = {
        @AuthorizationRule(
            roles = AuthorizationRole.COMPANY,
            condition = @AuthorizationConditionExpression(
                node = @AuthorizationConditionNode(variable = "vehicleId", conditionRule = AuthorizationConditionRule.OWNS_VEHICLE_BY_ID)
            )
        )
    }
)
```
Moving to an example with some more condition. Let's take the following expression:
`(owns_driver(driverId) AND (owns_vehicle(vehicleId) OR owns_device(deviceId)))`
Meaning, the account should own the driver (passed with the variable `driverId` and should owns either the vehicle (`vehicleId`) or the device (`deviceId`).
```java
@Authorization(
    rules = {
        @AuthorizationRule(
            roles = {AuthorizationRole.CLIENT, AuthorizationRole.COMPANY},
            condition = @AuthorizationConditionExpression(
                    node = @AuthorizationConditionNode(subExpressionId = "1"),
                    subExpressions = {
                        @AuthorizationConditionSubExpression(
                                id = "1",
                                operator = LogicalOperator.AND,
                                nodes = {
                                    @AuthorizationConditionNode(variable = "driverId", conditionRule = AuthorizationConditionRule.OWNS_DRIVER_BY_ID),
                                    @AuthorizationConditionNode(subExpressionId = "2")
                                }
                        ),
                        @AuthorizationConditionSubExpression(
                                id = "2",
                                operator = LogicalOperator.OR,
                                nodes = {
                                    @AuthorizationConditionNode(variable = "vehicleId", conditionRule = AuthorizationConditionRule.OWNS_VEHICLE_BY_ID),
                                    @AuthorizationConditionNode(variable = "deviceId", conditionRule = AuthorizationConditionRule.OWNS_DEVICE_BY_ID)
                                }
                        )
                    }
            )
        )
    }
)
```
An example with multiple rules:
```java
@Authorization(
    rules = {
        @AuthorizationRule(
            roles = AuthorizationRole.COMPANY,
            condition = @AuthorizationConditionExpression(
                node = @AuthorizationConditionNode(variable = "vehicleUuid", conditionRule = AuthorizationConditionRule.OWNS_VEHICLE_BY_UUID)
            )
        ),
        @AuthorizationRule(
            roles = AuthorizationRole.SYSTEM
        )
    }
)
```

# Authorization Filter
- We first check if the user is authenticated using the `SecurityContext` that should be defined with the `AuthenticationFilter`. So, the method/resource should be authenticated first to be authorized.
- If the request authenticated, we extract the request variables.
- `@Authorization` annotation defines the rules that should be tested in the filter. Now, we have to read these rules in the filter and check them.
- For every authentication rule, we check if the roles and the conditions were accepted. If that happens for one of the rules, we stop the tests and return. If no rule was accepted, we abort the request as unauthorized.

## Extracting the request variables
Request variables differ between different HTTP methods. `GET`, `POST`, `PUT`, and `DELETE` are the only HTTP methods that are accepted. Other than that, the request will be aborted with `Unsupported HTTP method`.
### `GET` and `DELETE` Requests
These request have their variables as parameters in the endpoint. They can be defined as:
- `Path Variables`: They are parameters predefined in the endpoint. Example `/api/v1/vehicle/{vehicleId}`. In this example we can see that this API accept a variable `vehicleId`.
- `Query Parameter`: If we want to pass the vehicle id to the resource method, we pass it as the following: `/api/v1/vehicle?vehicleId=1`.
For these types of HTTP methods, a multi-valued map with the variable name as the key, and a list of values as the value of the key, we can reach the variables to be tested. So, if we are passing `vehicleId` as path variable or query parameter, there will be a key/value in the map for it, for instance:
```
key: vehicleId
value: [123456]
```
### POST and PUT requests
variables in these requests are in the body. So, we need to process the body, extract the variables with their values and fill a multi-valued map by them.
Request bodies can have the values directly:
```json
{
    "vehicleId": 12345
}
```
Or it can be more complicated:
```json
{
    "somekey": {
        "maindata": [
            {
                "subdata": {
                    "vehicleId": 1
                    .
                    .
                },
                "subdata": {
                    "vehicleId": 2
                    .
                    .
                },
                "subdata": {
                    "vehicleId": 3
                    .
                    .
                }
            }
        ]
    }
}
```
In such case, the resulting multi-valued map should have:
```
key: vehicleId
value: [1, 2, 3]
```

# Authorization Condition Checker Service
Now, we have a multi-valued map of every variable with a list of values. We can check every condition by its variable with the matching variable in the map.
The `AuthorizationConditionCheckerService` is the service responsible of testing the conditions. Every `AuthorizationConditionRule` should have a matching checking service. For example, `ConditionOwnsVehiclesByIdsCheckerService` is responsible for testing the conditions on the owning of vehicles that are passed in the request by their ids. 
```java
@Stateless
@LocalBean
public class ConditionOwnsVehiclesByIdsCheckerService {

    @EJB
    protected AuthServiceRemote authService;

    public boolean check(Long accountId, List<Object> vehiclesIds) throws TrackingException {
        try {
            List<Long> ids = vehiclesIds.stream().map(v -> Long.parseLong(v.toString())).collect(Collectors.toList());
            return authService.doesAccountOwnVehciles(accountId, ids);
        } catch (Exception e) {
            throw new TrackingException(TrackingExceptionType.BadRequest, e.getMessage(), e);
        }
    }
}
```
## Adding New Authorization Condition Checker Service
To add new condition checker service, we need to do the following:
1. Add the new service in `SafeeTracking-services\src\main\java\com\safee\tracking\api\authorization`.
2. Add new condition rule in `SafeeTrackingClient\src\main\java\com\safee\tracking\api\authorization\AuthorizationConditionRule.java`.
3. Inject the service and use its case in `SafeeTracking-services\src\main\java\com\safee\tracking\api\authorization\AuthorizationConditionCheckerService.java`.