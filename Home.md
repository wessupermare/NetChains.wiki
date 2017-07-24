Welcome to the NetChains wiki!  
This is designed to serve as the man-page-esque document repository to document the NetChains Language.

# Getting Started
## Downloading
Either clone the whole repo for the source, or download the binary at NetChains/bin/release/NetChains.exe.

## Language Basics
NetChains is so-called because it is a direct, scriptable interface to the .NET framework with a chain-y method of constructing commands.
### Concepts
NetChains commands are formed of _phrases_ separated by double colons (::). Commands fall under one of two types:
* A selection/shift phrase starts with a bang (!) and is the name of an object to 'select'. You can think of selecting as class as moving into its scope. For instance, to use the WriteLine method you would first need to select the Console class with `!Console`. NOTE: you **cannot** select namespaces, only classes/enums/etc.
* An access/command allows you to use any of the members/methods in the selected class.  
Other notes:
* The parent variable, denoted with a dollar sign ($), allows you to access the most recently returned value in the chain. This is useful for processing user input or passing items from an enum to methods that are expecting them.
* Strings _do not_ require quotes (although they are allowed) unless they have spaces. In that case, either single or double quotes are acceptable. Back-ticks (\`) are allowed, but highly discouraged except as noted below. To escape quotes, encase them in the other kind (e.g. Say "Hello!" becomes `'Say "Hello!"'`).
### Classes
The NetChains interpreter assumes that you would like to use the System namespace, and imports it for you. Class selection commands are automatically rooted in System. For example, to use the System.Console class, type `!Console` (not `!System.Console`). You can also access objects within sub-namespaces using dot (.) notation (e.g. `!Threading.Thread`).
### Members
To use a member of a class/enum/etc, reference it by (case-sensitive) name. Don't forget to separate commands with the double colon. As an example, to get at the System.ConsoleColor "Red", type `!ConsoleColor::Red`.  
### Methods
As with members, methods are case-sensitive. Method calls are treated very similarly to member access requests by the interpreter. Thus, their usage is identical. NetChains doesn't care if a method call has brackets/parentheses unless there are arguments that are being passed through (like VB.NET, e.g. `!Console::ReadLine` is processed as would be expected). Quoted arguments require a single-double (i.e. a single quote (') followed by a double quote (")) to be passed to the underlying function (e.g. to write `Hello, World!` to the console, use `!Console::WriteLine('"Hello, World!"')`). Third-level quotes require back-ticks(\`).