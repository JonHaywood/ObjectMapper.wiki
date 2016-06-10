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

The second scenario is for when the type converter is a more complex. Perhaps you need to pass in arguments for how to configure the converter. The easiest way to do this is to extend the built in `TypeConverter` base class.

```cs
public class MyConverter : TypeConverter<MyClass, string>
{
    // maybe some complex configuration happens here
    public MyConverter(...) { }

    protected override string ConvertSource(MyClass source)
    {
        var resultStr = ...; // maybe some complex concatenation happens here
        return resultStr;
    }
}
```

In the above example we've created a type converter that will map a property of type "MyClass" to a string. Of course the source and destination types can be anything you'd like and are just passed in as type arguments. The process to tell ObjectMapper to use that type converter is the same:

```cs
var myConverter = new MyConverter(...); 
ObjectMapper.AddConverter(myConverter);
```