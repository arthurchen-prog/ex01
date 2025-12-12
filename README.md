# YouTube 视频下载器 (含AI逐字稿)

这是一个功能完整的Python程序，可以下载YouTube视频并保存为MP4格式，同时自动下载逐字稿。如果视频没有字幕，程序会使用AI（Whisper）自动生成逐字稿。

## 功能特点

- 支持下载YouTube视频
- 自动下载逐字稿（支持多种语言）
- **AI自动生成逐字稿**：当视频没有字幕时，使用OpenAI Whisper模型自动生成
- 生成两种格式的逐字稿：SRT字幕文件和纯文本文件
- 自动选择最高质量的MP4格式
- 保存到当前目录
- 显示视频信息（标题、长度、作者）
- 支持连续下载多个视频
- 智能文件名处理，移除非法字符

## 安装依赖

### 1. 安装FFmpeg

AI逐字稿功能需要FFmpeg。请先安装：

**Windows:**
- 下载FFmpeg: https://ffmpeg.org/download.html
- 解压并将bin目录添加到系统环境变量PATH中

**macOS:**
```bash
brew install ffmpeg
```

**Linux:**
```bash
sudo apt-get install ffmpeg
```

### 2. 安装Python依赖

```bash
pip install -r requirements.txt
```

注意：首次运行时，Whisper会自动下载AI模型（约140MB），请确保网络连接稳定。

## 使用方法

1. 运行程序：

```bash
python youtube_downloader.py
```

2. 程序启动后，会提示您贴入YouTube视频网址

3. 粘贴YouTube网址并按回车键

4. 程序会自动下载视频到当前目录

5. 下载完成后，可以选择继续下载其他视频或退出程序

## 示例

```
============================================================
YouTube 视频下载器 (含逐字稿)
============================================================

请贴入YouTube视频网址 (输入 'q' 退出): https://www.youtube.com/watch?v=example

正在获取视频信息...
标题: Example Video
长度: 180 秒
作者: Example Channel

正在获取逐字稿...
✓ 逐字稿下载完成! (语言: 英文)
逐字稿文件: Example_Video_transcript.srt
✓ 纯文本逐字稿已保存: Example_Video_transcript.txt

正在下载视频...
分辨率: 720p

✓ 视频下载完成!
保存位置: C:\Users\arthur\Downloads\claude_code_example\ex12-youtube
文件名: Example Video.mp4
```

## 输出文件

程序会为每个视频生成以下文件：

### 有字幕的视频：
1. **视频文件**: `视频标题.mp4` - MP4格式的视频文件
2. **SRT字幕文件**: `视频标题_transcript.srt` - 带时间戳的字幕文件
3. **纯文本文件**: `视频标题_transcript.txt` - 纯文本格式的逐字稿

### 没有字幕的视频（使用AI生成）：
1. **视频文件**: `视频标题.mp4` - MP4格式的视频文件
2. **AI SRT字幕文件**: `视频标题_transcript_AI.srt` - AI生成的带时间戳字幕
3. **AI纯文本文件**: `视频标题_transcript_AI.txt` - AI生成的纯文本逐字稿

## 逐字稿获取流程

1. **优先下载原生字幕**：按以下优先级自动选择
   - 中文（繁体/简体）
   - 英文
   - 其他任何可用语言

2. **AI自动生成**：如果视频没有字幕
   - 程序会询问是否使用AI生成逐字稿
   - 使用OpenAI Whisper模型进行语音识别
   - 自动生成带时间戳的SRT文件和纯文本文件
   - 支持多种语言的自动识别

## 注意事项

- 确保您有稳定的网络连接
- 下载视频需要一定时间，请耐心等待
- **AI逐字稿生成**：
  - 首次使用会下载Whisper AI模型（约140MB）
  - AI转录需要较长时间，视频越长耗时越久
  - 需要安装FFmpeg
  - 建议有足够的磁盘空间和内存
- 请遵守YouTube的服务条款和版权规定
- 仅下载您有权下载的内容

## 依赖库

- **pytubefix**: YouTube视频下载库
- **openai-whisper**: OpenAI的Whisper语音识别模型
- **torch**: PyTorch深度学习框架（Whisper依赖）
- **ffmpeg-python**: FFmpeg的Python封装

## 技术说明

本程序使用OpenAI的Whisper模型进行语音识别：
- 模型大小：base模型（约140MB）
- 识别准确度：高
- 支持语言：100+种语言
- 处理速度：取决于CPU性能和视频长度

## 常见问题

**Q: AI逐字稿生成很慢怎么办？**
A: 这是正常现象。Whisper模型需要处理整个视频的音频，时间较长。您可以：
- 使用性能更好的电脑
- 仅在必要时使用AI生成功能
- 优先选择有原生字幕的视频

**Q: 提示找不到FFmpeg怎么办？**
A: 请确保已安装FFmpeg并添加到系统PATH环境变量中。

**Q: AI生成的逐字稿准确吗？**
A: Whisper模型准确度很高，但可能会有少量错误。建议下载后检查和修正。
