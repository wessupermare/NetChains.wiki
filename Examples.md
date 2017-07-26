# Examples
## Hello, World!
    !Console::WriteLine('"Hello, World!"')
## Ask the user's name and greet them
    !Console::WriteLine('"What is your name?"')::ReadLine::WriteLine('"Hello, $"')
## Forkbomb
In a file called loop.net:  

    exec netchains "-p loop.net"
    