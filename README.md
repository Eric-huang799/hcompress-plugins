# hcompress 社区插件商店

提交插件：发布 GitHub Release，将 `.py` 插件文件作为附件上传即可。

## 插件格式

```python
# my_format.py — 放到 plugins/ 目录自动加载
from hcompress.plugins.builtin.formats import register

def handler(filepath, output_dir):
    # 你的解压逻辑
    pass

register(b"\xXX\xXX", "format-name", handler)
```

## 内置插件（无需下载）

| 插件 | 格式 |
|---|---|
| bomb_guard | 压缩包炸弹检测 (100:1) |
| parallel_compress | 多进程并行压缩 (3.1×) |
| formats | ZIP / 7z / RAR / Gzip / Bzip2 / XZ / TAR / Zstd / Brotli / LZ4 |
