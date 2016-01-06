OpenRest provides DTO mechanism that is similar to Projection mechanism in Spring Data Rest. Every DTO is an object created from JSON web request and then it is mapped to specified entity field by field in POST and PUT requests or by getters/setters in PATCH requests. Uknown, final and static fields are ignored. The idea behind DTO mechanism was to decrease the number of controllers' endpoints and create, update entities by using DTOs, events and services.

## Configuration

Add `openrest-dto` dependency.

Add `@EnableOpenRestDto` to your configuration class.

 
## @Dto

`@Dto`  marks DTO classes.

`@Dto` parameters:

- `entityType` - entity type which will be created from or merged with this dto
- `name` - name of this dto which should be passed in POST, PUT, PATCH query parameter named `dto`. When name is not specified dto won't be exported, and could be used only as nested object in other dto.
- `type` - the type of dto, whether it will be used for entity creation, merging or both.

## CreateMapper and UpdateMapper

By default entities are created or merged with dto by mapping all matching fields or getters/setters. To have more controll over the process you should create bean that implements CreateMapper or UpdateMapper interface.

## @Nullable

If a dto is used with PATCH requests, there is no way to tell if its field was deliberately set to null or wasn't initialized (no such field in JSON request). Such field should be mark with `@Nullable`

`@Nullable` parameters:

- `value` - Name of a boolean flag field which holds information whether this field was set to null or not initialized eg.
```
@Nullable("nameSet")
private String name;
private boolean nameSet = false;
 
public void setName(String name){
    this.name = name;
    this.nameSet = true; 
}
```
## @Value

`@Value` annotations can be used with DTOs in the same way as in Projections

## BeforeCreateMappingHandler and BeforeUpdateMappingHandler

BeforeCreateMappingHandler and BeforeUpdateMappingHandler are invoked before dto to entity mapping. They are useful when you need to process dto or entity before mapping. OpenRest uses these handlers for `@Value` fields evaluation, validation and authorization.

## Events

To default Spring Data Rest events OpenRest adds four new: `@HandleAfterCreateWithDto`, `@HandleAfterSaveWithDto`, `@HandleBeforeCreateWithDto`, `@HandleBeforeSaveWithDto`. The concept of the events is the same. Added ones just holds DTO object in context.

## POST, PUT, PATCH requests

`POST, PUT, PATCH /resource?dto=dtoName`