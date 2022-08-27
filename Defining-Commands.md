CLImber uses reflection to discover valid commands in your codebase. It does this by looking for classes decorated with CommandClassAttribute.

CommandClassAttribute can only be applied to Classes and Classes can only be decorated with a single instance of CommandClassAttribute.

CommandClassAttribute has only one required argument: the command name. The command name is expected to be the first argument passed to the executing assembly. CLImber treats the command name as string so technically it is possible to support command names that include spaces. This would require the user of the program to enclose the command in quotations:

`calculator "add numbers" 1 2 3 4 5`

In the preceding example the program calculator accepts a command named "add numbers". In general this is poor practice since it requires users of your program to go through the extra step of wrapping commands in quotations and this is less than intuitive.

Best practice is to make command names something concise that does not include spaces.