Custom maps are different than [type converters](./TypeConverter) in that they let you have full control how one type is mapped to another. This is useful for more complex scenarios where you want to define precisely how an object is created and how it is mapped to.

## Configuring a Custom Map - Lambda

Similar to a type converter a custom map can be configured in two ways. The first is a simple lambda function.

```cs
ObjectMapper.AddMap<PersonModel, PersonDto>((context, model) =>
{
    var dto = new PersonDto();
    dto.Id = model.Id;
    dto.Name = model.FullName;
    return dto;
});

PersonModel model = GetModel();
PersonDto dto = ObjectMapper.Map<PersonDto>(model);
```

In this example we've told ObjectMapper to always use the provided lambda function when mapping a "PersonModel" type to a "PersonDto" type. It will be invoked when we make the `Map` call and our resulting dto object will have the `Id` and `Name` property set.

What if we want to do another map for convenience within our custom map? Use the provided mapping context object.

```cs
ObjectMapper.AddMap<PersonModel, PersonDto>((context, model) =>
{
    var dto = context.Map<PersonModel, PersonDto>(model); // creates new dto and maps from the model
    dto.Name = "Test"; // do further configuration
    return dto;
});
```
Do not use another static `ObjectMapper.Map` within the custom map as it will result in an infinite loop. Instead use the mapping context.

## Configuring a Custom Map - Class

The second way to configure a custom map is to use a class. This is useful when it is not trivial to create the object or list it's mappings. Here's an example of a more complex scenario.

```cs 
public class PersonCustomMap : ObjectMap<PersonModel, PersonDto>
{
    private readonly IPersonDtoFactory personFactory;

    public PersonCustomMap(IPersonDtoFactory personFactory)
    {
        this.personFactory = personFactory;
    }

    protected override PersonDto MapObject(IObjectMapperContext mapperContext, PersonModel source)
    {
        var dto = personFactory.Create(source.PersonType);
        dto.Id = source.UniqueId + "-" + source.Id;
        dto.Configuration = GetConfiguration();

        return dto;
    }

    protected string GetConfiguration() 
    {
        ... // potentially complex stuff happens here
    }
}
```
As you can see, the custom map allows greater structure and flexibility when there are more moving pieces. To use this custom map use the same `AddMap` method.

```cs
var personFactory = GetPersonFactory();
var personCustomMap = new PersonCustomMap(personFactory); 

ObjectMapper.AddMap(personCustomMap);
```

Or if you're custom map doesn't take any constructor arguments you can just call:

```cs
ObjectMapper.AddMap<PersonCustomMap>(); // if PersonCustomMap's constructor has no parameters
```