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