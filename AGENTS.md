---
description: |
  Repository coding rules and verification steps:
  - C++11 and Arduino compatibility in src/
  - prefer "= delete" for non-copyable/non-movable classes
  - verify MSVC unit tests and Arduino sketches with arduino-cli
---

# Project Overview

Template State Machine (`tsmlib`) is a header-only C++11+ UML state machine library.

- `src/`: Library headers (`tsm.h` entry point; `lokilight.h` is Loki-derived).
- `examples/`: Arduino example sketches (`*.ino`).
- `vsprojs/`: Visual Studio solution (`TemplateStateMachine.slnx`), desktop examples, and VSCppUnit tests (`vsprojs/UnitTests/`).

# C++11 & Arduino Compatibility

- Keep `src/` headers dependency-free and compatible with C++11 or higher.
- Code in `src/` must compile both under `#if defined(ARDUINO)` (no `<type_traits>`, `<typeinfo>`, or RTTI) and on desktop MSVC/GCC.

# Prefer `= delete` for Non-Copyable / Non-Assignable Classes

When reviewing, editing, or refactoring C++ code in this repository, if you encounter classes that disable copying or assignment using the C++98/03 idiom—declaring the copy constructor and/or copy assignment operator (`operator=`) as `private` without providing an implementation—recommend replacing those declarations with `= delete` (placed in `public:`).

## Pattern to flag

```cpp
class Foo {
private:
    Foo(const Foo&);
    Foo& operator=(const Foo&);
};
```

## Recommended replacement

```cpp
class Foo {
public:
    Foo(const Foo&) = delete;
    Foo& operator=(const Foo&) = delete;
};
```

## Guidelines

- Always suggest using `= delete` directly instead of leaving `private` declarations unimplemented.
- If appropriate for the class, also mention disabling move operations (`Foo(Foo&&) = delete;` and `Foo& operator=(Foo&&) = delete;`) or adopting a shared helper macro (such as `NO_COPY_NO_MOVE(CLASS)`).
- Explain briefly why: `= delete` expresses intent explicitly and turns accidental copies—even from member functions or `friend`s—into clear compile-time errors instead of linker errors.

# Verification

After making changes, verify both the MSVC unit tests and the Arduino sketches:

## MSVC Unit Tests

- Build `vsprojs\TemplateStateMachine.slnx` with `MSBuild.exe` for `x64` (`Debug` and `Release`).
- Run `vstest.console.exe /Platform:x64` against the solution output DLLs (`vsprojs\x64\Debug\UnitTests.dll` and `vsprojs\x64\Release\UnitTests.dll`).

## Arduino Sketches (`arduino-cli`)

- Compile each sketch under `examples/` (`examples\LedOnOff`, `examples\LedOnOff_GoF`, `examples\LedOnOff_Qpn`, `examples\LedOnOff_switch`, `examples\Washingmachine`, `examples\Washingmachine_Qpn`) with `--fqbn arduino:avr:uno --library .` so the local repository `src/` headers are used instead of any globally installed library version.
