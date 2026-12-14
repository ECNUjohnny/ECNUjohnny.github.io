+++
date = "2026-04-29"
author = "Johnny"
title = "Makefiles and g++ Command-Line Options"
description = "Notes on compiling and linking C++, library search paths, pattern rules, and header dependencies."
tags = ["g++", "GNU", "Makefile"]
+++

These are my notes from a conversation with Gemini. I’ve grouped the questions by topic here and kept the [original Chinese conversation](/zh-cn/posts/makefile-and-g++-command-args/) in full.

## What does `cc -o edit $(objects)` do?

Suppose a Makefile contains this assignment.

```makefile
objects = main.o display.o insert.o search.o
```

When make expands `$(objects)` in the recipe, the command becomes

```bash
cc -o edit main.o display.o insert.o search.o
```

`cc` is the C compiler driver. Each input is already an object file, so this command runs the link step. The `-o` option names the resulting executable `edit`. For a C++ program I generally use `g++` as the linker driver so that the C++ runtime libraries are included.

## How does g++ find headers and libraries?

| Option | Example | Purpose |
|---|---|---|
| `-I` | `-I/usr/local/include` | Add a directory to the header search path during preprocessing. |
| `-L` | `-L/usr/local/lib` | Add a directory to the library search path during linking. |
| `-l` | `-lglfw` | Ask the linker for a particular library, such as `libglfw.so` or `libglfw.a` on Linux. |

For example, if the source contains `#include <GLFW/glfw3.h>` and the file is at `/usr/local/include/GLFW/glfw3.h`, point `-I` at the directory containing `GLFW`. A command for a Linux graphics project might look like this.

```bash
g++ main.cpp -o my_render_app -I/usr/local/include -L/usr/local/lib -lglfw -lGL -lm
```

The linker needs a library name even when it knows the directory. Put libraries after the object files that use them, especially with static archives.

A missing header typically leads to a preprocessing error. If the compiler sees the declaration but the linker cannot find the definition, the diagnostic often says “undefined reference.” Check which files are in the link command as well as the search paths.

### What does `~` mean in a path?

On Unix, `~/test` refers to the current user’s home directory followed by `test`. With the appropriate user lookup, `~hchen/test` refers to a directory under hchen’s home. GNU make supports tilde expansion in file names. On Windows the expansion can depend on how `HOME` and the build environment are set up. Project-relative paths avoid depending on a particular user’s home directory.

## Calling a function defined in a different source file

If `a.cpp` calls `fun1` and `b.cpp` defines it, put the declaration in a shared header. Include that header from both source files. This lets the compiler check the calls and catch incompatible definitions in the implementation file. It also keeps shared types, such as a structure passed to the function, in one place.

```bash
g++ -c a.cpp -o a.o
g++ -c b.cpp -o b.o
g++ a.o b.o -o main
```

The first two commands translate each source file separately. The linker then resolves the reference from `a.o` using the definition in `b.o`. The same principle works when a library supplies the definition.

```bash
g++ a.cpp -o main -L D:/Code/MyEngine/lib/ -lengine
```

A static library groups object files into an archive. A shared library provides code that a program can load at runtime. In either case the calling source still needs a declaration.

## How does a source file become an executable?

```bash
g++ test01.cpp -o test.exe
```

One invocation normally runs four stages.

| Stage | What happens | Typical output |
|---|---|---|
| Preprocessing | Expand macros and include headers. | Preprocessed C++ source (`.ii`) |
| Compilation | Check and translate the source to assembly. | `.s` |
| Assembly | Encode the instructions as machine code with symbol and relocation information. | `.o` |
| Linking | Combine object files and libraries and resolve references. | An executable such as `test.exe` |

An object file can still refer to symbols defined elsewhere. The executable is the result of linking those pieces together. Separate object files also make incremental builds possible. Changing one source file usually only requires recompiling that file and relinking.

To inspect the intermediate files, ask the driver to keep them.

```bash
g++ -save-temps test01.cpp -o test.exe
```

## Reading a graphics assignment’s Makefile

Here is the example from my notes, with tabs before the recipe commands.

```makefile
INCFLAGS  = -I /usr/include/GL
INCFLAGS += -I /mit/6.837/public/include/vecmath
LINKFLAGS  = -lglut -lGL -lGLU
LINKFLAGS += -L /mit/6.837/public/lib -lvecmath
CFLAGS = -O2
CC = g++
SRCS = main.cpp
OBJS = $(SRCS:.cpp=.o)
PROG = a0

all: $(SRCS) $(PROG)

$(PROG): $(OBJS)
	$(CC) $(CFLAGS) $(OBJS) -o $@ $(INCFLAGS) $(LINKFLAGS)

.cpp.o:
	$(CC) $(CFLAGS) $< -c -o $@ $(INCFLAGS)

depend:
	makedepend $(INCFLAGS) -Y $(SRCS)

clean:
	rm $(OBJS) $(PROG)
```

- `+=` appends flags. The include paths locate the graphics headers and the linker flags specify the libraries.
- `-O2` enables optimization. This example uses `CC` and `CFLAGS` for C++. Many C++ Makefiles use `CXX` and `CXXFLAGS`.
- `$(SRCS:.cpp=.o)` substitutes the suffix of each matching source file. Here the result is `main.o`.
- `$(PROG)` expands to `a0`. Building it requires the object files in `$(OBJS)`.
- In a recipe, `$@` is the current target and `$<` is the first prerequisite.

### What happens when I type just `make`?

By default make starts with the first eligible target, often called `all`. The name is a convention. You can make several programs prerequisites of a single target.

```makefile
.PHONY: all clean
all: renderer analyzer
```

Make follows the prerequisite graph and runs recipes as needed. In the graphics example it checks whether `main.o` needs to be built from `main.cpp`, then whether `a0` needs to be linked. It can skip work if the outputs are up to date.

Declaring a target phony avoids a same-named file interfering with a command target. A separate `clean` rule runs when requested with `make clean`. It is outside the chain of prerequisites for `all`.

### How do suffix and pattern rules work?

The suffix rule `.cpp.o:` describes how to compile a C++ source file into an object file with the same stem. A pattern rule makes that relationship explicit.

```makefile
%.o: %.cpp
	$(CXX) $(CXXFLAGS) $(INCFLAGS) -c $< -o $@
```

For `main.o` the stem is `main`, so the prerequisite is `main.cpp`. The same rule can handle additional files as the project grows.

A static pattern rule restricts the pattern to a specified list of targets. For example, two groups of C sources can use different optimization settings.

```makefile
$(DATA_OBJS): %.o: %.c
	$(CC) -O3 -c $< -o $@

$(IMAGE_OBJS): %.o: %.c
	$(CC) -O2 -c $< -o $@
```

## How do header changes trigger a rebuild?

Suppose `render.cpp` and `physics.cpp` both include `math_utils.h`. Adding a field to `Vector3` in that header may change its layout. If make only knows about the source files, it may reuse object files compiled with the old layout.

The example’s `make depend` invokes `makedepend` to scan include directives and add dependencies like these to the Makefile.

```makefile
render.o: render.cpp math_utils.h camera.h
physics.o: physics.cpp math_utils.h collision.h
```

Now editing `math_utils.h` invalidates both objects. Changing only `camera.h` affects the renderer. The `-I` options help the scanner find project headers, and `-Y` limits the system header search.

With g++ you can also generate dependency files while compiling.

```makefile
%.o: %.cpp
	$(CXX) $(CXXFLAGS) $(INCFLAGS) -MMD -MP -c $< -o $@

-include $(OBJS:.o=.d)
```

`-MMD` writes dependencies for user headers, `-MP` adds dummy targets for headers, and `-include` tolerates missing dependency files on the first build. A clean build can remove generated files when necessary. Tracking dependencies keeps ordinary edits from requiring a full rebuild.

## Two side questions from the conversation

**What does Code Runner do in VS Code?** It runs a configured command for the active language. That’s convenient for small examples. For a project with several translation units, the command still needs to invoke the appropriate build or link step.

**Does the receiving host always deliver packets to the transport layer in sending order?** IP provides best-effort delivery. Packets can arrive out of order or be lost. TCP uses sequence numbers and buffering to provide an ordered byte stream to the application. UDP does not provide that ordering guarantee.
