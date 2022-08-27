Once a command has been defined using the CommandClassAttribute CLImber will need to determine how to handle that command. Once again, reflection is used so that you can direct CLImber to possible command handling methods. 

Any method in a class decorated with CommandClassAttribute that is decorated with CommandHandlerAttribute will be considered a candidate for handling execution of the command. Multiple methods can be decorated with the CommandHandlerAttribute. CLImber will consider all of the available handler methods in the class when processing a set of command line arguments.

