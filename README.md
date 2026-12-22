[![MSBuild and MSTest](https://github.com/mrstefangrimm/TemplateStateMachine/actions/workflows/msbuild.yml/badge.svg)](https://github.com/mrstefangrimm/TemplateStateMachine/actions/workflows/msbuild.yml)
[![Compile Sketches](https://github.com/mrstefangrimm/TemplateStateMachine/actions/workflows/compile-sketches.yml/badge.svg)](https://github.com/mrstefangrimm/TemplateStateMachine/actions/workflows/compile-sketches.yml)

# Template State Machine

A C++ library to create UML<sup>1</sup> state machines in C++.

- TSM creates state machines with a smaller memory footprint than state machines using polymorphism (C++ virtual methods or C function pointers).
- TSM uses C++ templates to generate the state machine in a modern, declarative style.

Table 1 compares TSM with other implementations on an Arduino. Using an `enum` and a state variable uses the least memory. The GoF<sup>2</sup> design pattern example uses more memory than TSM, requires more code for less functionality, and is not a UML state machine. The QPN<sup>3</sup> example uses more memory because it also creates an active object and a message queue.

| Example sketch            | enum [bytes]                                                 | tsm [bytes]                                                  | GoF<sup>2</sup> [bytes]                                      | qpn<sup>3</sup> [bytes]                                      |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| LED On/Off (ROM/RAM)      | 1914/186  [![run](res/test_icon.png)](https://wokwi.com/projects/374747201871025153) | 2118/199  [![run](res/test_icon.png)](https://wokwi.com/projects/374516923308308481) | 2622/212  [![run](res/test_icon.png)](https://wokwi.com/projects/374415929109364737) | 3976/289  [![run](res/test_icon.png)](https://wokwi.com/projects/374738713053150209) |
| Washing machine (ROM/RAM) |                                                              | 2606/207  [![run](res/test_icon.png)](https://wokwi.com/projects/374746180590399489) |                                                              | 4404/295  [![run](res/test_icon.png)](https://wokwi.com/projects/374738815795777537) |

> Table 1: Memory usage comparison across implementations for two examples. LED On/Off has two states; Washing machine has five states, one of which contains sub-states. Compiled with Arduino CLI 1.6.1 using default compiler settings.

Table 2 compares the incremental ROM, RAM, and Lines of Code (LOC) between TSM and QPN. While both perform similarly in memory delta, they use different techniques: TSM uses C++ templates to generate the state machine, whereas QPN uses a `switch` statement per state.

| Example | Program Space (ROM) [bytes] | Dynamic Memory (RAM) [bytes] | LOC (number of ";") |
| ------- | --------------------------- | ---------------------------- | ------------------- |
| tsm     | 3400 - 2464 = 936           | 207 - 199 = 8                | 58                  |
| qpn     | 5204 - 4324 = 880           | 295 - 289 = 6                | 110                 |

> Table 2: Incremental memory consumption and Lines of Code (LOC) for TSM and QPN.

TSM provides a modern, declarative way to program UML state machines where states can have `entry`, `exit`, and `doit` methods, and transitions can have actions and guards.

---
[1] UML: Unified Modeling Language. The [Getting Started](#getting-started) section describes what TSM covers.

[2] GoF: Gang of Four. The example state machine implements the State design pattern.

[3] QPN: [Quantum Platform Nano](https://github.com/QuantumLeaps/qpn) by Quantum Leaps. The examples were created with the [QM modeler](https://www.state-machine.com/qm/).

### Compatibility

TSM is compatible with the Arduino toolchain that comes with the Arduino IDE. It requires C++11 or higher and has no external library dependencies.

### Installation

To use TSM in an Arduino sketch, download the [latest release](https://github.com/mrstefangrimm/TemplateStateMachine/releases) and follow the [instructions to import a .zip library](https://docs.arduino.cc/software/ide-v1/tutorials/installing-libraries). On other platforms, add the `src/` folder to your include paths.

## When should you use state machines?

To learn about state machines in depth, I recommend the book *Practical UML Statecharts in C/C++* by Miro Samek. Also worth watching is [Rise of the State Machines](https://www.youtube.com/watch?v=Zb6xcd2as6o) by Kris Jusiak.

## When should you use TSM?

At this time, you should only use TSM for experimentation or hobby projects, as its runtime behavior has not yet been sufficiently tested for production use.

[QPN](https://github.com/QuantumLeaps/qpn) has been around for years and does an excellent job.

While experimenting with how to use C++ templates to generate a state machine, [Boost.SML](https://github.com/boost-ext/sml) was released. SML also uses C++ templates to declaratively program state machines, though newer versions no longer support C++14.

## Why should you use TSM?

With TSM, you write state classes that encapsulate both state and behavior. Examples of the opposite approach are the [Stateless C# library](https://github.com/dotnet-state-machine/stateless) and [Boost.SML](https://github.com/boost-ext/sml), where state classes are not an inherent part of the design.

With TSM, you can define the state lifecycle model. In strict UML, a state object is created on entry and destroyed on exit, which can cause heap fragmentation—one reason developers usually implement states as Singletons<sup>4</sup>. With TSM, you can choose a predefined model or implement your own.

---

[4] Singleton: Design pattern

## Getting Started

The example with states `A`, `AA`, `AAA`, `AAB`, and `B` is a good starting point. Once you scroll down to `main`, you will see how straightforward TSM is to use. Try experimenting with it: what happens if you dispatch `B_AA` (read: "to B from AA") when already in `B`? In what order are the `exit` methods called when in state `AAA` and `B_AA` is dispatched?

https://wandbox.org/permlink/0RRO72sSNMh2O1nQ

[![statemachine example](res/sm_example_uml.png)](https://wandbox.org/permlink/0RRO72sSNMh2O1nQ)[![statemachine example](res/sm_example_code.png)](https://wandbox.org/permlink/0RRO72sSNMh2O1nQ)

> Figure 1: A state machine example with states, sub-states, and sub-sub-states, including transitions from a sub-state to a higher-level state.

### Step by step

#### Step 1

Specify whether you want your states to be static singletons or dynamically allocated with `new` and `delete`. TSM provides these predefined options:

| Comparator              | Factory          | Description                                                  |
| ----------------------- | ---------------- | ------------------------------------------------------------ |
| MemoryAddressComparator | SingletonCreator | TSM creates a single static instance for each state.         |
| VirtualTypeIdComparator | FactoryCreator   | TSM allocates a state object on the heap when entering a state and destroys it when exiting. `VirtualTypeIdComparator` does not require RTTI; states must implement `getTypeId()` returning a unique ID. |
| RttiComparator          | FactoryCreator   | TSM allocates a state object on the heap when entering a state and destroys it when exiting using C++ RTTI (non-Arduino). |

All states in a state machine must share the same `StatePolicy`.

```C++
// Define the policy, in this case Singleton states
using StatePolicy = State<MemoryAddressComparator, true>;

// Derive your states from BasicState and SingletonCreator
struct LedOn : public BasicState<LedOn, StatePolicy, true>, SingletonCreator<LedOn> {
  template<class Event>
  void entry(const Event&) {
    digitalWrite(LED_BUILTIN, HIGH);
  }
};

struct LedOff : public BasicState<LedOff, StatePolicy, true>, SingletonCreator<LedOff> {
  template<class Event>
  void entry(const Event&) {
    digitalWrite(LED_BUILTIN, LOW);
  }
};
```

#### Step 2

Define the events and transitions. Events can be empty structs or classes with attributes. In this example, the `Timeout` event simply triggers a state change and has no attributes.

```C++
// Event
struct Timeout {};

// Transitions from LedOn to LedOff and vice versa.
using ToOnFromOff = Transition<Timeout, LedOn, LedOff, NoGuard, NoAction>;
using ToOffFromOn = Transition<Timeout, LedOff, LedOn, NoGuard, NoAction>;
```

#### Step 3

Set up the state machine. TSM requires an initial transition, even though this is optional in UML.

```C++
using Transitions =
  Typelist<ToOnFromOff,
  Typelist<ToOffFromOn,
  NullType>>;

// Initial transition to LedOff
using InitTransition = InitialTransition<LedOff, NoAction>;
using Sm = Statemachine<Transitions, InitTransition>;

Sm statemachine;
```

#### Step 4

State machines have `begin()` and `end()`. `begin()` triggers the initial transition and `end()` triggers the final transition. States require a final transition as soon as they have sub-states.

The `setup()` and `loop()` functions complete the step-by-step example:

```C++
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  statemachine.begin();
}

void loop() {
  statemachine.dispatch<Timeout>();
  delay(1000);
}
```

## Tests

Unit tests are part of the Visual Studio solution (`vsprojs/TemplateStateMachine.sln`) and use the Microsoft C++ Unit Testing Framework (VSCppUnit).

## Software Toolchain

| Tool                         | License           |
| ---------------------------- | ----------------- |
| Arduino IDE                  | GPL               |
| avrdude                      | GPL               |
| gcc                          | GPL               |
| Visual Studio Community 2022 | Microsoft license |

Libraries

| Library   | License           |
| :-------- | ----------------- |
| Arduino.h | LGPL              |
| VSCppUnit | Microsoft license |

## License

This software is licensed under the [Apache License, Version 2.0](LICENSE).

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a>

This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License. To view a copy of this license, visit http://creativecommons.org/licenses/by-sa/4.0/ or send a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.
