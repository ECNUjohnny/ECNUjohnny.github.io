+++
authors = "Johnny"
title = "Python 文件操作和 Linux 命令笔记"
date = "2026-09-25"
tags = [
    "python",
    "os",
    "linux",
]
+++

## 用 Python 复制文件

`shutil` 模块提供了两种常用方法。

```
import shutil

shutil.copy(source, target)

shutil.copyfile(source, target)

```

`copyfile` 的目标路径要包含文件名。`copy` 也接受目录作为目标，并会额外复制文件的权限位。

## 遍历目录

```
files = os.listdir(path)

with os.scandir(path) as entries:
    for entry in entries:
        entry.name
        entry.is_file()
        entry.is_dir()
        entry.path

```

`listdir` 返回名称列表。若还需要判断每一项是文件还是目录，`scandir` 提供的 `DirEntry` 对象往往可以省去额外的系统调用。

## Linux 命令行

下面两行分别统计当前目录中可见的子目录和普通文件数量。

```bash
ls -l | grep "^d" | wc -l

ls -l | grep "^-" | wc -l

```

### rsync 和 7-Zip 的用法

```bash

rsync [options] source target

7z <command> [options] <archive_name> [files...]

```

#### rsync

| 短选项 | 长选项 | 作用 |
|---|---|---|
| `-a` | `--archive` | 归档模式，等价于 `-rlptgoD` |
| `-v` | `--verbose` | 显示详细传输信息 |
| `-z` | `--compress` | 传输时压缩数据 |
| `-r` | `--recursive` | 递归复制目录 |
| `-l` | `--links` | 保留符号链接 |
| `-p` | `--perms` | 保留文件权限 |
| `-t` | `--times` | 保留修改时间 |
| `-g` | `--group` | 保留所属组 |
| `-o` | `--owner` | 保留所有者 |
| `-D` | `--devices --specials` | 保留设备文件和特殊文件，创建设备文件需要相应权限 |
| `-h` | `--human-readable` | 以易读的单位显示数值 |
| — | `--progress` | 显示传输进度 |
| — | `--delete` | 删除目标目录中源端没有的文件 |
| — | `--exclude=PATTERN` | 排除匹配的文件 |
| — | `--include=PATTERN` | 包含匹配的文件 |

#### 7-Zip

| 命令 | 作用 |
|---|---|
| `a` | 添加文件到压缩包 |
| `e` | 解压到同一目录，忽略原目录结构 |
| `x` | 按原目录结构解压 |
| `l` | 列出压缩包内容 |
| `d` | 从压缩包中删除文件 |
| `t` | 测试压缩包的完整性 |
