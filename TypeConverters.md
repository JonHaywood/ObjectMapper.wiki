In ObjectMapper a "TypeConverter" is used when a match is found for property on the source and destination objects but the types are different. You may still want to map properties in this scenario. TypeConverters allow you to do that.

TypeConverters are small and specific. They only map from the source type to the destination type.

## Built-In TypeConverters

Some common type converters are already built for you. Look in the `ObjectMapper.TypeConverters` namespace to find them. To configure ObjectMapper to use one just call the `AddConverter` method:

```cs
var dateTimeToString = new DateTimeToString("MM/dd/yyyy HH:mm:ss.fff");
ObjectMapper.AddConverter(dateTimeToString);
```

## Custom TypeConverters

If you need to build your own type converter there are two ways. The first is for a simple use case where your code may just be a one-liner. In this case your type converter can just be a lambda:

```cs
Mapper.AddConverter<PersonAddress, string>(source => source.Address1 + ", " + source.Address2);
```

In the above example whenever a property of type "PersonAddress" was matched and the destination property was a string, then it would automatically get mapped using the above function.