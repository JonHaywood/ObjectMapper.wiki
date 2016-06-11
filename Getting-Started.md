ObjectMapper has a very simple API. You can call it like this:

```cs
var personDto = ObjectMapper.Map<PersonDto>(personModel);
```
or like this:

```cs
var personDto = ObjectMapper.Map<PersonModel, PersonDto>(personModel);
```

If you have an existing instance that you want to overwrite you can call it like this:

```cs
var existingPersonDto = ObjectMapper.Map<PersonModel, PersonDto>(personModel, existingPersonDto);
```

At this time dynamic objects are not supported. Anonymous objects are however and can be passed in like any other object.

```cs
var source = new {Name = "Test"};
var destination = ObjectMapper.Map<Person>(personModel);
```

## Mapping Collections
Mapping collections is as easy as mapping individual objects. Just tell ObjectMapper what type of element is in the source collection and the type of element in the destination collection. It will map an IEnumerable for you which you can manipulate as needed.

```cs
List<PersonModel> personModels = GetPersons();
IEnumerable<PersonDto> personDtos = ObjectMapper.Map<PersonModel, PersonDto>(source);
```

If you have a collection which only implements `IEnumerable` and not `IEnumerable<T>` you can still call the same method and you only need to specify the destination type.

```cs
ArrayList personModels = GetPersons();
IEnumerable<PersonDto> personDtos = ObjectMapper.Map<PersonDto>(source);
```

## ObjectMapper Instances
ObjectMapper can also be used as an individual instance. This may be preferable, for instance if you want to use dependency injection to pass in a particular ObjectMapper. All the calls to configure ObjectMapper are available on the instance as well.

```cs
IObjectMapperInstance mapper = new ObjectMapperInstance();
var destination = mapper.Map<MyObject>(source);
```


