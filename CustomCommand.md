CustomCommand is an abstract class that you have to implement to make your own commands, which contains a few abstract methods you have to override.

## **Methods**
### **public abstract string Command()**
Override this and return a string which will be a command. e.g `return "mycommand";` would make it accessible as /mycommand.

### **public abstract int[] InputCount()**
Override this and return a new int array with the size you want, this is basically how much arguments you want your command to have. e.g `return new int[3]` will make your command able to have 3 arguments you can use later on.

### **public abstract string Usage()**
Override this and return a string which shows the usage of your command, this is the string that will be shown when it is accessed by the command `/usage`. e.g `return "/mycommand <Number>";`

### **public abstract string Description()**
Override this and return a string which shows the description of your command, this is the string that will be shown when it is accessed by the command `/description`. e.g `return "This command does something.";`.

### **public abstract void Action(string[] args)**
Override this and implement your command's functionality, in other words, this is where you put what your command does.
args is the array of arguments that the player inputs, e.g `/mycommand ten 4 10`. ten would be args[0], 4 would be args[1] and 10 would be args[2]. Warning: You must take care that if the player inputs something that is used wrongly/would cause an error in your code then it's best if you try..catch it to prevent a crash from occurring. Although most crashes are prevented normally from the CommandsMod itself.