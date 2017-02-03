CommandHandler is the class where commands are stored, and contains a method for adding them.

# Fields
### internal static Dictionary`<string, CustomCommand>` Commands;
This is the dictionary that stores all the commands, commands must be added to this dictionary in order for them to function.

#Methods
###public static void AddCommand(CustomCommand custom)
This is the method that you can use to add your commands to the dictionary, if you have a command named `MyCommand` and you want to add it then simply call `CommandHandler.AddCommand(new MyCommand());`