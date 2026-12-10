# C++ Modules 00–04

> C++98 · 42 curriculum

A collection of standalone exercises that introduces C++ classes, object lifetime, and object-oriented design.

![Virtual dispatch. A base-class interface can call different derived implementations.](docs/project-diagram.svg)

## Module guide

| Module | Topics | Example |
| --- | --- | --- |
| [00](cpp_Module00/) | Classes and basic I/O | Megaphone and phone book |
| [01](cpp_Module01/) | Allocation, references, and object lifetime | Zombie exercises |
| [02](cpp_Module02/) | Fixed-point numbers and operator overloading | `Fixed` |
| [03](cpp_Module03/) | Inheritance | `ClapTrap` |
| [04](cpp_Module04/) | Virtual functions and polymorphism | Animal, Cat, and Dog |

## Run one exercise

Exercises have their own Makefiles. Use Make and a C++ compiler, then start with the megaphone example.

~~~bash
cd cpp_Module00/ex00
make
./megaphone "hello, c++"
~~~
