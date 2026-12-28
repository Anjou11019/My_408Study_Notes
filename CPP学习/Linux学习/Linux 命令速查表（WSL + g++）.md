## 1. 目录导航

| 命令 | 作用 |
|---|---|
| `pwd` | 显示当前所在目录 |
| `cd ~/code/leetcode` | 进入指定目录 |
| `cd ..` | 返回上一层 |
| `cd ../..` | 返回上两层 |
| `cd -` | 回到上一次所在目录 |
| `cd` | 回到主目录 `~` |
| `cd /` | 进入根目录 |

## 2. 查看

| 命令 | 作用 |
|---|---|
| `ls` | 列出当前目录内容 |
| `ls -l` | 详细信息（权限/大小/时间） |
| `ls -a` | 包括隐藏文件（.开头） |
| `ls -la` | 详细 + 隐藏，最常用 |
| `ls -lh` | 大小显示成 K/M/G |
| `ls -lt` | 按修改时间排序，最新在前 |
| `tree` | 树形显示目录 |
| `tree -L 2` | 只显示 2 层 |
| `tree --charset=ascii` | 纯 ASCII 画线，防乱码 |
| `cat file` | 一次打印文件全部内容 |
| `cat -n file` | 带行号 |
| `less file` | 分页查看，q 退出 |
| `head -20 file` | 前 20 行 |
| `tail -20 file` | 后 20 行 |
| `stat file` | 文件元信息 |
| `file a.out` | 判断文件类型 |

## 3. 创建

| 命令 | 作用 |
|---|---|
| `touch a.cpp` | 创建空文件 |
| `mkdir dir` | 创建目录 |
| `mkdir -p a/b/c` | 创建多级目录 |
| `code a.cpp` | VSCode 新建/打开（不存在自动建） |
| `nano a.cpp` | nano 新建/打开 |
| `vim a.cpp` | vim 新建/打开 |

## 4. 删除（慎用）

| 命令 | 作用 |
|---|---|
| `rm a.cpp` | 删文件 |
| `rm a.cpp b.cpp` | 删多个文件 |
| `rm -i a.cpp` | 删前询问 |
| `rmdir dir` | 删空目录 |
| `rm -r dir` | 递归删目录及内容 |
| `rm -rf dir` | 强制递归删，不询问（危险） |

⚠️ `rm -rf` 不进回收站，删了就没。别对 `~`、`/` 用。

## 5. 复制 / 移动 / 重命名

| 命令 | 作用 |
|---|---|
| `cp a.cpp b.cpp` | 复制文件 |
| `cp -r dir1 dir2` | 复制目录 |
| `mv a.cpp b.cpp` | 重命名 / 移动 |
| `mv a.cpp dir/` | 移动到目录 |

## 6. 编辑

| 操作 | nano | vim |
|---|---|---|
| 进入编辑 | 直接输入 | 按 `i` |
| 保存 | `Ctrl+O` 回车 | `Esc` 后 `:w` |
| 退出 | `Ctrl+X` | `Esc` 后 `:q` |
| 保存并退出 | `Ctrl+O` 回车 `Ctrl+X` | `Esc` 后 `:wq` |
| 不保存退出 | `Ctrl+X` 后按 `N` | `Esc` 后 `:q!` |

## 7. 编译与运行（g++）

| 命令 | 作用 |
|---|---|
| `g++ main.cpp -o main` | 编译成可执行文件 main |
| `g++ main.cpp` | 不写 -o，默认生成 a.out |
| `./main` | 运行当前目录的 main |
| `./a.out` | 运行当前目录的 a.out |
| `g++ -std=c++17 -O2 -Wall -g main.cpp -o main` | 刷题推荐完整写法 |
| `gcpp main.cpp -o a.out` | 用 alias（见下） |
| `gcpp main.cpp -o a.out && ./a.out` | 编译成功才运行 |

### g++ 常用选项

| 选项 | 作用 |
|---|---|
| `-std=c++17` | 指定 C++ 标准（力扣用 17/20） |
| `-O2` | 优化，跑得快 |
| `-Wall` | 打开常见警告 |
| `-Wextra` | 更多警告 |
| `-g` | 生成调试信息，gdb 用 |
| `-o 名字` | 指定输出文件名 |
| `-c` | 只编译不链接，生成 .o |

### 为什么是 `./a.out` 不是 `a.out`

Linux 不会自动在当前目录找命令，`a.out` 会去 PATH 里找 → 找不到。
`./a.out` 明确说"当前目录下的 a.out"。

### `&&` 的含义

前一条命令成功（退出码 0）才执行后一条。
`g++ x.cpp -o a.out && ./a.out`：编译过了才运行。

### 一个 a.out 覆盖问题

同一目录只有一个 a.out，新编译直接覆盖旧的，不报错。
想保留多个：`g++ 0001.cpp -o 0001`，然后 `./0001`。

## 8. 调试

| 命令 | 作用 |
|---|---|
| `gdb ./a.out` | 启动 gdb |
| `g++ -g main.cpp -o main` | 编译时加 -g 才能调试 |
| VSCode 里按 F5 | 图形化调试（需装 C/C++ 扩展） |

## 9. 权限与包管理

| 命令 | 作用 |
|---|---|
| `sudo apt install tree` | 安装软件包（任意目录执行） |
| `sudo apt update` | 更新软件源索引 |
| `sudo apt remove tree` | 卸载 |
| `chmod +x file` | 给文件加可执行权限 |

## 10. alias（命令别名）

### 添加

编辑 `~/.bashrc`（注意是隐藏文件，不是文件夹）：

```bash
nano ~/.bashrc