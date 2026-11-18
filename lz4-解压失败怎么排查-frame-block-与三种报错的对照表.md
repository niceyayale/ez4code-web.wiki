# LZ4 解压失败怎么排查：Frame、Block 与三种报错的对照表

> 


# LZ4 解压失败怎么排查：Frame、Block 与三种报错的对照表

同事丢来一个 .lz4 文件，LZ4 解压时双击没反应，7-Zip 打开报「不支持的压缩方法」，命令行 lz4 又提示 magic number 不对。这类问题九成不是文件坏了，而是解压工具假设了错误的格式层次。LZ4 有两种合法封装（frame 与 raw block），还允许在文件里混入可跳过的附加段，认错一层就会报错。下面把三种最常见报错和对应处理写清楚。

## 一、先认清两层格式

| 层次 | 起始标识 | 典型来源 | 能否直接解压 |
|---|---|---|---|
| LZ4 Frame | 4 字节 magic `04 22 4D 18` | lz4 CLI、多数归档工具 | 可以，按 frame 解析 |
| LZ4 Raw Block | 无 magic，直接是数据 | 应用内嵌压缩（如部分数据库/游戏资源） | 不可以，需要块大小与解压后长度 |
| Skippable Frame | magic `50 2A 4D 18` + 4 字节长度 | 允许工具附加元数据 | 跳过该段继续解 |

Frame 格式由 LZ4 官方规范定义（github.com/lz4/lz4 的 doc/lz4_Frame_format.md），头部包含版本、块独立性标志、最大块大小与可选的 content size、字典 ID、校验和。raw block 没有任何自描述信息，必须由调用方告知每块压缩后与解压后的长度。

## 二、LZ4 解压的三种报错与处理

### 1. Error 66: Unsupported frame descriptor

多半是文件其实是 raw block，或被别的容器包了一层（例如 .tar.lz4 里又是 .lz4）。处理顺序：先用 `xxd -l 8 file.lz4` 看前四字节——不是 `04 22 4d 18` 就不要用 frame 解析器。

```bash
xxd -l 8 sample.lz4
# 0422 4d18 64 70  b0 03   ← frame，正常
# 1f8b 0800 ...            ← gzip，扩展名骗人
```

### 2. Decoded size mismatch / 解压后截断

Frame 里 content size 是可选字段。缺失时解压器只能靠流结束标志判断，遇到被截断的文件就会不报错但少数据。校验方式：解压后比对 sha256，或让工具输出实际字节数再与来源核对。LZ4 frame 默认带 block checksum 时能发现单块损坏，但整文件级完整性仍要靠外层哈希。

### 3. .tar.lz4 被当成单个文件解

`.tar.lz4` 是先 tar 再 lz4，正确顺序是 `lz4 -d x.tar.lz4 | tar -xf -`。直接对 .tar.lz4 解压只得到 tar 流，看不到目录结构，这是最常见的误判。

## 三、块大小与参数：为什么同一条命令在两台机器结果不同

lz4 命令行 1.9.x 默认最大块大小 4 MB，`-B4`～`-B7` 分别对应 64 KB、256 KB、1 MB、4 MB。块大小是**编码时写入 frame 头**的，解码时必须按头部声明分配缓冲区；用 `-B7` 压的文件在只支持 64 KB 块的旧解码器上会报 block size 超限。

```bash
lz4 -B4 -9 big.log big.log.lz4   # 64 KB 块，兼容性最好
lz4 -B7 big.log big.log.lz4      # 4 MB 块，压缩率略高，老解码器可能拒绝
lz4 -l big.log big.log.lz4       # legacy 格式，只有 lz4 自己认
```

另外 `-BD` 打开块依赖（默认关闭），会提高压缩率但让随机解压变慢；`--content-size` 把原始长度写进头部，便于校验，代价是头部多 8 字节。这三项都在 doc/lz4_Frame_format.md 里有明确定义，排查跨机器不一致时优先核对它们。

## 四、浏览器里解的边界

在线工具的优势是不装软件，但要看清它是否支持 frame 与 tar.lz4：只支持 frame 的工具遇到 raw block 必然失败。纯前端实现通常用 WASM 或纯 JS 解码，文件不上传，内存与磁盘由浏览器配额决定；超大文件（数 GB）即使在本地解，也可能因为单次 ArrayBuffer 分配失败而中断，这类情况应改用命令行分块处理。需要快速确认文件是不是标准 frame 时，可以用 ez4code.com 的 LZ4 解压页先试一次，失败信息会直接指出是 magic 不对还是块大小超限。

## 五、常见问题

**Q：为什么 Linux 上 lz4 -d 成功，Windows 上的 7-Zip 却报错？**
7-Zip 的部分版本只认 frame 且不处理 skippable frame；命令行 lz4 会跳过附加段。优先用官方 CLI 或明确标注支持 frame 的工具。

**Q：解压出来的文件比原文件小很多，是不是坏了？**
先确认压缩前是否用 tar 打包（目录会被压成流）。若来源本身是 raw block，解压器可能只吐出了第一块。

**Q：能不能只解压其中一部分？**
Frame 允许块独立（block independence 标志为 1），此时可以从任意块开始解码；若标志为 0，块之间有依赖，必须从头解。

## 六、判断顺序

看 magic → 确认 frame 还是 raw block → 确认是否 tar 包了一层 → 比对解压后哈希。四步里任意一步跳过，都会得到「工具坏了」的错误结论。

---

## About Ez4Code - Programming Tools Platform

Online programming tools and code learning platform for developers

## Links

- **Website**: [https://ez4code.com](https://ez4code.com)
- **Read this article on our blog**: [https://niceyayale.github.io/ez4code-web/blog/lz4-解压失败怎么排查-frame-block-与三种报错的对照表.html](https://niceyayale.github.io/ez4code-web/blog/lz4-解压失败怎么排查-frame-block-与三种报错的对照表.html)
- **More articles**: [Blog Home](https://niceyayale.github.io/ez4code-web/blog/)
- **GitHub**: [https://github.com/niceyayale/ez4code-web](https://github.com/niceyayale/ez4code-web)

---

*Published on 2026-11-18 | Part of the Ez4Code - Programming Tools Platform Wiki*
