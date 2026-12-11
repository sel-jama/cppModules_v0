# C++ Modules 00–04

[Exercise design and implementation](#exercise-design-and-implementation) · [Build and execution conventions](#build-and-execution-conventions)

Five short stops through the first half of the 42 C++ curriculum. Each exercise builds independently.

1. **[00 · Classes and I/O](cpp_Module00/)** — Start with the megaphone, then inspect how the phone book stores contacts.
2. **[01 · Object lifetime](cpp_Module01/)** — Follow the zombie exercises through allocation, references, and destruction.
3. **[02 · Operator overloading](cpp_Module02/)** — Read [Fixed.cpp](cpp_Module02/ex02/Fixed.cpp) to see a fixed-point value expose arithmetic operators.
4. **[03 · Inheritance](cpp_Module03/)** — Start with the base [ClapTrap class](cpp_Module03/ex00/ClapTrap.hpp).
5. **[04 · Polymorphism](cpp_Module04/)** — Compare the Animal and WrongAnimal examples in [the first exercise](cpp_Module04/ex00/).

### Start with the smallest executable

~~~sh
cd cpp_Module00/ex00
make
./megaphone "hello, c++"
~~~

Use Make and a compiler with C++98 support.

## Exercise design and implementation

The collection progresses from console I/O and class state into value semantics and dynamic dispatch. Every exercise is a separate executable and carries its own Makefile. There is no shared application entry point or root-level build target.

| Module | Mechanism demonstrated in source |
| --- | --- |
| 00 | Phone book command handling, contact fields, indexed display |
| 01 | Stack/heap object lifetime, references, pointer-based collaboration, text replacement |
| 02 | Fixed-point storage, integer/float conversion, arithmetic and comparison operators |
| 03 | Base-class state, inherited actions, derived trap types |
| 04 | Virtual dispatch, Animal/WrongAnimal comparison, derived Cat/Dog behavior |

### Fixed-point representation

[Fixed.cpp](cpp_Module02/ex02/Fixed.cpp) stores the scaled raw integer internally and converts values at the interface. Overloaded operators let test programs use ordinary arithmetic syntax while the class controls representation. Inspect the implementations when reasoning about conversion rounding and multiplication/division precision.

### Object lifetime and polymorphism

The early zombie programs expose allocation and destruction order in their output. Human and Weapon exercises make reference and pointer choices observable. Later trap classes build on inheritance, and the Animal examples show how dispatch depends on the base interface’s virtual declaration.

## Build and execution conventions

Use Make and a C++98-capable compiler. Change into an individual `exNN` directory, run `make`, then launch the executable named by that directory’s Makefile. `make clean`, `make fclean`, and `make re` manage that exercise’s objects and binary.

The megaphone example is a small first check. Its purpose is to uppercase the provided arguments. More involved exercises include their own `main.cpp` drivers. Their printed constructor/destructor traces are useful when inspecting object-copy and lifetime behavior. C++98 is the target standard, so modern language features should not be assumed from the use of a current compiler.
