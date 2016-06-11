Custom maps are different than [type converters](./TypeConverter) in that they let you have full control how one type is mapped to another. This is useful for more complex scenarios where you want to define precisely how an object is created and how it is mapped to.

## Configuring a Custom Map

Similar to a type converter a custom map can be configured in two ways. The first is a simple lambda function.

```cs
ObjectMapper.AddMap<PersonModel, PersonDto>(model =>
{
    var dto = new PersonDto();
    dto.Id = model.Id;
    dto.Name = model.FullName;
    return dto;
});

PersonModel model = GetModel();
PersonDto dto = ObjectMapper.Map<PersonDto>(model);
```

In this example we've told ObjectMapper to always use the provided lambda function when mapping a "PersonModel" type to a "PersonDto" type. It will be called when we make the `Map` call and our resulting dto object will have the `Id` and `Name` property set.