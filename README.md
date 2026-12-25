# starry-night-but-brainfuck

用纯 Brainfuck 编写的彩色《星月夜》字符画，运行后向终端输出 132×52 的 ANSI 字符画。

![preview](preview.png)

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `starry_night_color.bf` | 纯 Brainfuck 源程序（41,110 字节） |
| `preview.ansi` | 程序实际输出的原始 ANSI 文本（14,523 字节） |
| `preview.png` | 由 `preview.ansi` 渲染得到的预览图 |

## 输出说明

- 尺寸：132 列 × 52 行
- 字符集：10 级灰度字符 ` .:-=+*#%@`
- 颜色：ANSI 256 色前景 + 深蓝色真彩色背景
- 建议使用宽度至少 132 列、支持 256 色和真彩色背景的终端

可以直接查看原始输出：

```bash
cat preview.ansi
```

## 编译与运行

### 使用配套的 BF → C 转换器

配套仓库：[brainfuck-interpreter](https://github.com/MAS-W-415/brainfuck-interpreter)

```bash
git clone https://github.com/MAS-W-415/brainfuck-interpreter.git
rm -f starry_night_color.c
python3 brainfuck-interpreter/BF2C.py starry_night_color.bf
gcc starry_night_color.c -o starry_night_color
./starry_night_color
```

> `BF2C.py` 会以追加模式写入同名的 `.c` 文件，重复转换前需要先删除旧的 `.c` 文件。

### 使用任意 Brainfuck 解释器

`starry_night_color.bf` 是标准 Brainfuck 程序，不读取输入，只向标准输出打印字符画：

```bash
bf starry_night_color.bf
```

也可以把输出保存到文件：

```bash
bf starry_night_color.bf > output.ansi
```
