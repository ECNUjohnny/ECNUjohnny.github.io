+++
date = "2026-09-22"
author = "Johnny"
title = "os.path 与 pathlib 常用操作对照"
tags = ["python", "file system"]
+++

| 操作 | os.path | pathlib |
|---|---|---|
| 拼接路径 | `os.path.join(base, "sub", "file.txt")` | `base / "sub" / "file.txt"` |
| 取文件名 | `os.path.basename(p)` | `Path(p).name` |
| 取扩展名 | `os.path.splitext(p)[1]` | `Path(p).suffix` |
| 取父目录 | `os.path.dirname(p)` | `Path(p).parent` |
| 判断路径是否存在 | `os.path.exists(p)` | `Path(p).exists()` |
| 判断是否为文件 | `os.path.isfile(p)` | `Path(p).is_file()` |
| 判断是否为目录 | `os.path.isdir(p)` | `Path(p).is_dir()` |
| 获取绝对路径 | `os.path.abspath(p)` | `Path(p).resolve()` |
| 列出目录中的文件和子目录 | `os.listdir(p)` | `Path(p).iterdir()` |
| 创建目录 | `os.makedirs(p, exist_ok=True)` | `Path(p).mkdir(parents=True, exist_ok=True)` |
