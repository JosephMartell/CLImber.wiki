Once a command has been defined using the CommandClassAttribute CLImber will need to determine how to handle that command. Once again, reflection is used so that you can direct CLImber to possible command handling methods. 

Any method in a class decorated with CommandClassAttribute that is decorated with CommandHandlerAttribute will be considered a candidate for handling execution of the command. Multiple methods can be decorated with the CommandHandlerAttribute. CLImber will consider all of the available handler methods in the class when processing a set of command line arguments.

In the following class definition:
    
    [CommandClass("add", ShortDescription = "Add numbers together")]
    public class Add
    {
        [CommandHandler]
        public void AddNumbers(decimal num1, decimal num2)
        {
            Console.WriteLine($"Answer: {num1 + num2}");
        }
    }

The AddNumbers method has been defined as a handler for the `add` command. Notice also that the arguments for the AddNumbers method are defined as decimals. CLImber will handle converting from the default string type of arguments to the type required by the AddNumbers method. CLImber can do this for any argument type as long as it has a converter to use.

By default, CLImber can convert string arguments to: int, float, double, and decimal. You can register other type converters as needed for your specific cases. For example, you can register an additional converter for IP Addresses:
    
    private static readonly CLIHandler _handler = new CLIHandler();
    static void Main(string[] args)
    {
        _handler.RegisterTypeConverter<IPAddress>(s => IPAddress.Parse(s));
    }

The above code would register the IPAddress type with CLImber so it can convert between the default string type to the IPAddress type.

Referring back to the original AddNumbers example:

    [CommandClass("add", ShortDescription = "Add numbers together")]
    public class Add
    {
        [CommandHandler]
        public void AddNumbers(decimal num1, decimal num2)
        {
            Console.WriteLine($"Answer: {num1 + num2}");
        }
    }

More than two numbers can be added at a time. It would be beneficial for the AddNumbers method to handle any number of numbers. This can be accomplished by changing the argument to an array:

    [CommandClass("add", ShortDescription = "Add numbers together")]
    public class Add
    {
        [CommandHandler]
        public void AddNumbers(decimal[] numbers)
        {
            Console.WriteLine($"Answer: {numbers.Sum()}");
        }
    }

When CLImber is determining which method to call it will prefer methods that match the exact number of arguments provided. However, if a method signature with an exact match cannot be found CLImber will try to find methods that take a variable number of arguments. In the above example the AddNumbers method will handle any number of numbers. 
