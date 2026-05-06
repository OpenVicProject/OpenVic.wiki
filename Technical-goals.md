# Cross-platform determinism
Every in-game day goods are produced, wages are paid, events are fired and battles fought. This results in many data changes.
For multiplayer, the simulation data must stay synchronised. Transmitting all changes every day is cumbersome and slow.
Instead we merely transmit the actions taken by the human players. This requires the simulation to be fully deterministic so every instance produces the same result given the same input. As hardware, operation systems and even compilers can behave differently, the code is carefully written in a cross-platform deterministic way that uses a subset of operations guaranteed to produce the same results.

## Fixed point math
Floating point math is not cross-platform deterministic, integer math is.
The simulation uses fixed point math instead of floating point math for this reason.
Fixed points are essentially integers shifted by a hardcoded amount of precision bits.

# Pointer stability
When an item is moved to a different address, existing pointers to the old address become invalid.
Containers like `std::vector<T>` move elements when growing their capacity.
There are alternative container types that avoid this:
- array<T,SIZE> / C-array [Official documentation](https://en.cppreference.com/w/cpp/container/array.html) requires a compile-time constant size
- memory::FixedVector<T> [Source](https://github.com/OpenVicProject/OpenVic-Simulation/blob/master/src/openvic-simulation/types/FixedVector.hpp) requires runtime maximum capacity before construction
- plf::colony<T> [Official documentation](https://www.plflib.org/colony.htm) requires insertion order is unimportant

# Strong type definitions
A number can represents many different concepts: mass, velocity, energy, an index, a year, etc. To improve clarity and prevent accidentally mixing concepts, different types are used to represent different things. Foonathan's type_safe is used for this, see [his github](https://github.com/foonathan/type_safe/blob/main/example/strong_typedef.cpp).

# No exceptions
TODO @spartan?