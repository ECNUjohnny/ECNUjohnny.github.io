+++
date = "2026-09-16"
author = "Johnny"
title = "用 Makefile 编译多个 C++ 源文件"
tags = ["g++", "GNU", "Makefile"]
+++

```
CXX = g++
DEPEND = -MMD -MP
COMMAND = -o

test04: test05.o test04.o
	$(CXX) test05.o test04.o $(COMMAND) test4.exe

test05.o: test05.cpp
	$(CXX) $(DEPEND) -c test05.cpp $(COMMAND) test05.o

test04.o: test04.cpp
	$(CXX) $(DEPEND) -c test04.cpp $(COMMAND) test04.o

.PHONY: clean

clean:
	del /Q /F *.o test04.exe

-include $(wildcard *.d)

```

`test04.cpp` 包含头文件 `test05.h`。头文件声明了 `func`，对应的实现写在 `test05.cpp` 里。可以用上面的 Makefile 分别编译两个源文件，再把两个目标文件链接成可执行文件。

建议在 `test05.cpp` 里也包含 `test05.h`，这样编译器就能检查函数定义与声明是否一致。
