# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **learning/reference collection of data-structure & algorithm
implementations**, not a deployable application. There are **no long-running services,
no databases, no package manager, and no build system** (no Maven/Gradle/CMake/Makefile).
"Running the project" means compiling and running an individual example program.

### Toolchain (already present in the base image)
- `javac`/`java` — OpenJDK 21 (used for the Java examples; this is the cross-platform part of the repo).
- `g++` — GCC 13 (only relevant to the C example, see caveat below).

There are no project-managed dependencies to install, so the startup update script is a no-op.

### Java examples — how to build & run
Java sources live under `数据结构与算法经典问题解析/`. Each subfolder (e.g.
`ch03/0306SingalList`, `ch04/040601SimpleArrayStack`, `IdeaTest`, ...) is a **standalone
IntelliJ IDEA project** whose source root is `<project>/src`, with packages under `com.jw.*`.
There is no IDE-independent build file, so compile/run directly with the JDK:

```bash
proj="数据结构与算法经典问题解析/ch04/040601SimpleArrayStack"
out=$(mktemp -d)
javac -encoding UTF-8 -d "$out" $(find "$proj/src" -name '*.java')
java -Dfile.encoding=UTF-8 -cp "$out" com.jw.stack.Main   # fully-qualified Main class
```

Non-obvious notes:
- **Always pass `-encoding UTF-8`** to `javac` and `-Dfile.encoding=UTF-8` to `java`.
  Sources and console output contain Chinese text; without UTF-8 you get mojibake or
  compile errors.
- The fully-qualified `Main` class differs per project (`com.jw.singallist.Main`,
  `com.jw.list.Main`, `com.jw.stack.Main`, `com.jw.tp01.Main`). Derive it from the path
  of `Main.java` under `src`.
- A few `Main.main()` methods are intentionally **empty** (`ch03/0310LooseList`,
  `ch03/TestProjectLinux01`, `IdeaTest`), so producing **no output is expected** and is
  not a failure.
- There is **no lint or automated test suite** for the Java code — "testing" is simply
  compiling and running each `Main`.

### C example (BubbleSort) — Windows/Visual Studio only
`算法_Algorithm/冒泡法排序_BubbleSort/C/BubbleSort/` is a Visual Studio solution
(`.sln`/`.vcxproj`) with an MSTest unit-test project. It **cannot be built with `g++` on
Linux without modifying the sources**, because:
- the `.cpp`/`.h` files are **UTF-16 (LE, with BOM) encoded**, and
- they include **Windows-only headers** (`stdafx.h` → `<tchar.h>`, `targetver.h` →
  `<SDKDDKVer.h>`).

Since environment setup must not modify existing code, this C project is **out of scope on
Linux** and should be built/tested on Windows with Visual Studio/MSBuild.
