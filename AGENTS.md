---
description: |
  Repository coding rules:
  - prefer "= delete" for non-copyable/non-movable classes
  - verify Arduino sketches with arduino-cli
---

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

# Do Not Modify `PolynomialRegression.h`

`PolynomialRegression.h` is third-party-derived code and must not be modified.

## Guidelines

- Never edit, reformat, or refactor `PolynomialRegression.h`.
- Work around any interface or allocation constraints in callers (e.g., `prfServo.h`) rather than changing `PolynomialRegression.h`.

# Verify Arduino Sketches with `arduino-cli`

During the verification step after making changes, always try to compile all `*.ino` example sketches using `arduino-cli`.

## Guidelines

- Compile each sketch under `examples/` (e.g., `examples\LedOnOff`, `examples\LedOnOff_GoF`, `examples\LedOnOff_Qpn`, `examples\LedOnOff_switch`, `examples\Washingmachine`, `examples\Washingmachine_Qpn`) with `--fqbn arduino:avr:uno --library .` so the local repository `src/` headers are used instead of any globally installed library version.
