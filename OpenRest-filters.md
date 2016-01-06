OpenRest filters allows to query application resources (entities) with predefined predicates. Those predicates could be concatenated at request time to build a complete query. 

## Configuration

Add `openrest-filters` and `openrest-filters-querydsl` dependecies.

Add `@EnableOpenRestQueryDslFilters` annotation to your configuration class.

## @PredicateRepository

`@PredicateRepository` marks a class that holds set of `Predicate`'s. Annotation's parameters: 

- `value` - entity type
- `defaultedPageable` - if set to `false` resources will be returned without pagination regardless of `defaultedPageable` values in `ExpressionMethod`s

If `PredicateRepository` is defined for some entity its repository interface hase to extend `PredicateContextQueryDslRepository<T>`.

```
@PredicateRepository(User.class)
public class UserPredicates {

    @Predicate
  	public BooleanExpression usernameEq(String username){
  		return QUser.user.username.eq(username);
  	}
  	@Predicate
  	public BooleanExpression emailEq(String email){
  		return QUser.user.email.eq(email);
  	}
  	@Predicate
  	public BooleanExpression active(){
  		return QUser.user.active.eq(true);
  	}
}
```

## Predicate

`@Predicate` marks exported methods. Those predicates could be then concatenated in GET requests. There are four types of `Predicate`'s:

- FILTER - `Predicate`'s that return QueryDsl `BooleanExpression`. Those predicates could be referenced in `filter` parameter
- STATIC_FILTER - `Predicate`'s that return QueryDsl `BooleanExpression` added to every request
- SEARCH - `Predicate` that could be used like query methods (`/resource/search/search_expression_method`). Those methods should also return `BooleanExpression`.
- sort - `Predicate`'s that returns QueryDsl `NumberExpression`. Those methods could be referenced in sort parameter

`@Predicate` parameters:
- `name`
- `type` - predicate type (SEARCH | FILTER)
- `defaultedPageable` - if set to `false` resources will be returned without pagination. This parameter works only for SEARCH predicates
- `joins` - array of `Join`'s that need to be added to query when `Predicate` is used.

#### Join

`@Join` parameters:

- `value` - entity's association name that will be left joined with entity
- `fetch` - flag indicating whether association should be fetched

## StaticFilter

`@StaticFilter` marks predicates as static filters. Returned `BooleanExpression` will be added to every request for entity.

`@StaticFilter` parameters:

- `parameters` - array of SpEl Strings that after evaluation will be passed to expression method as its parameters
- `offOnCondition` - SpEL String that has to evaluate to boolean. If true static filter won't be added to query.

To make use of `offOnCondition` parameter you have to implement `StaticFilterConditionEvaluator` and add it to `PredicateContextBuilderFactory` with setter.

## GET requests

OpenRest GET request has its own syntax:

`GET /repository/search/search_predicate(param1;param2)?orest&filter=predicate(param1;);or;predicate;and;predicate...`

`GET /repository?orest&filters=predicate;or;predicate;and;predicate&filter=predicate;or;...`

`GET /repository?orest&count`

`GET /repository/search/search_predicate(param)?orest&count`

- `orest` parameter is non-optional
- if `Predicate` has any optional parameter it can be ommited eg. `priceBetween(1;)` `priceBetween(;2)`
- if `Predicate` does not have any parameters then parentheses should be ommitted
- if there is no `PredicateRepository` for entity OpenRest will return status code 404
- available logical operators:
  - `;or;`
  - `;and;`
- logical expressions cannot be enclosed in brackets