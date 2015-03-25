# Reflector
Welcome to the reflector wiki!

## Why?

Programming .NET reflection with this approach is more straightforward for me and I hope it is for others.

## How?

Reflector gives you simple access to members, methods and properties via string indexers.

### Creating root reflector object:

    IReflector root = Reflector.CreateRootReflector<YourClass>();

from already created instance:

    IReflector root = Reflector.CreateRootReflector(YourInstanceOfYourClass);

### Members:

    root["NameOfMemberOfYourClass"].Value = ...;

### Methods:

    root["NameOfMethodOfYourClass"].Invoke();

with parameters:

    root["NameOfMethodOfYourClass"].Invoke(3);

### Properties:

    root["NameOfPropertyOfYourClass"].Value = ...;

### Are Combined:

    root["NameOfPropertyOf..."]["NameOfMethodOf..."].Invoke();

## What?

Reflector is a simple wrapper class of typical access patterns that are generally used in .NET reflection programming.

### Important!

Reflector is not about type safety! 