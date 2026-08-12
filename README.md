# cvt - 通用文件格式转换工具

一行命令搞定格式转换，支持 250+ 种输入格式，涵盖音频、视频、图像、文档。

## 下载

| 平台 | 文件 | 安装方式 |
|------|------|----------|
| Windows | `cvt.exe` | 放入 `C:\Windows`，CMD 输入 `cvt` 即可运行 |
| Linux | `cvt_*.deb` | `sudo dpkg -i cvt_*.deb && sudo apt install -f` |
| Linux | `cvt-linux` | `chmod +x cvt-linux && ./cvt-linux` |
| macOS  | `cvt-macos-x86_64` | `chmod +x cvt-macos-x86_64 && ./cvt-macos-x86_64` |
| 源码 | `cvt.py` | Python 3.13+，`pip install -r requirements.txt` 后运行 |

## 系统要求

- **Windows**: Windows 10/11（EXE 已内置 FFmpeg，无需额外安装）
- **Linux**: 任意 x86_64 发行版，需安装 FFmpeg（`sudo apt install ffmpeg`）
- **macOS**: macOS 11+，需安装 FFmpeg（`brew install ffmpeg`）
- **内存**: 建议 4GB+（大文件转换需要）

## 快速开始

### 交互模式
前提：文件的目录应为C:\windows\cvt.exe
直接运行程序，按提示操作即可：

```bash
cvt
```

程序会引导你选择文件、选择输出格式、确认转换。

### 命令行模式（批量转换）

```bash
# 将当前目录及子目录下所有 .mp4 转为 .mp3
cvt .mp4 to .mp3 -to "D:\输出目录"

# PDF 转 DOCX（高精度保留布局）
cvt .pdf to .doc -to "D:\输出目录" --high

# PDF 转 DOCX（低精度仅文本，速度快）
cvt .pdf to .doc -to "D:\输出目录" --low

# 音频格式转换
cvt .flac to .mp3 -to "D:\输出目录"
```

### 参数说明

| 参数 | 说明 |
|------|------|
| 第1参数 | 源格式（如 `.mp4`），遍历目录中所有该格式文件 |
| `to` | 关键字，固定写法 |
| 第3参数 | 目标格式（如 `.mp3`） |
| `-to` | 输出路径，后跟绝对路径（不存在则自动创建） |
| `--high` | PDF 转 DOC 高精度模式（保留布局、表格、图片） |
| `--low` | PDF 转 DOC 低精度模式（仅提取文本） |

## 功能特性

- **250+ 种输入格式自动识别** - 音频、视频、图像、文档一键分类
- **音频转视频** - 自动生成黑色背景画面，将音频文件转为视频
- **图像转视频** - 将单张图片转为 5 秒视频片段
- **PDF 转 DOCX** - 支持高精度（保留布局）和低精度（仅文本）双模式
- **批量转换** - 递归遍历子目录，自动处理文件名冲突
- **交互式 + CLI 双入口** - 新手用交互模式，老手用命令行

## 支持的转换

| 输入类型 | 可转换输出 |
|----------|-----------|
| 音频 (mp3, wav, flac, aac, ogg, m4a 等 40+ 种) | 音频、视频 |
| 视频 (mp4, avi, mov, mkv, wmv, webm 等 50+ 种) | 视频、音频 |
| 图像 (jpg, png, gif, bmp, webp, tiff 等 30+ 种) | 图像、视频 |
| PDF 文档 | DOC、DOCX（可选高精度/低精度） |

## 作者声明
若代码有bug，请给sunkaiwei-cmd@qq.com发邮件反馈问题，喜欢的话请给个star，感谢支持!

## 从源码构建

### 依赖安装

```bash
pip install pyinstaller moviepy pillow pdf2docx pdfminer.six python-docx
```

### Windows

```bash
pyinstaller --onefile --console --name 'cvt' cvt.py --clean --noconfirm
```

### Linux

```bash
chmod +x make.sh linux.sh
sudo ./linux.sh    # 安装构建依赖
./make.sh 1.0.0    # 构建 DEB 包
```

### macOS

```bash
chmod +x make_macos.sh
./make_macos.sh 1.0.0
```

### GitHub Actions 自动构建

仓库已配置 GitHub Actions 工作流，当发布 Release 或手动触发时，自动构建三个平台的二进制文件：

- Windows: `cvt.exe`
- Linux: `cvt-linux` + `cvt_*.deb`
- macOS: `cvt-macos`（Universal Binary，同时支持 Intel 和 Apple Silicon）

## 项目结构

```
├── .github/workflows/build.yml   # GitHub Actions 自动构建配置
├── cvt.py                         # Python 源代码
├── cvt.exe                        # Windows 可执行文件（构建产物）
├── make.sh                        # Linux DEB 构建脚本
├── linux.sh                       # Linux 构建环境准备脚本
├── make_macos.sh                  # macOS 构建脚本
├── dist/                          # 发布目录
│   ├── README.md                  # 发布说明
│   ├── cvt.exe                    # Windows 可执行文件
│   ├── cvt-linux                  # Linux 独立二进制
│   ├── cvt_*.deb                  # Linux DEB 安装包
│   ├── cvt.py                     # Python 源码
│   ├── make.sh                    # Linux 构建脚本
│   └── linux.sh                   # Linux 环境准备脚本
├── README.md                      # 本文件
└── .gitignore
```

## 开源协议

MIT
