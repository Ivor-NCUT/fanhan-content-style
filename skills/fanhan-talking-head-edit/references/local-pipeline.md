# 本地剪辑流水线与排错（百炼 CLI + ffmpeg）

本文件替代已弃用的 ChatCut 流程，说明本地口播剪辑的执行细节、资源保护与常见排错。

## 1. 资源保护与单任务约束

- 启动任何 `ffmpeg` 编解码或长耗时本地处理前，先检查 `sysctl vm.swapusage && memory_pressure | tail -1`。
- 若 swap 已占用超过 2GB 或系统压力为 warn/critical，先向用户报告并等待确认，禁止擅自启动重型渲染。
- 一次只跑一个重型本地命令，统一加 `nice -n 20` 并限制线程（如 `ffmpeg -threads 4`），放后台记录日志并轮询进度；发现 swap 持续暴涨立刻中止。

## 2. 音轨提取与百炼转写

- 原片通常超过 1GB，先无损提取音轨为轻量 `.m4a`（或 16kHz 单声道音频）再送百炼：
  ```bash
  nice -n 20 ffmpeg -threads 4 -y -i "<source.mp4>" -vn -c:a copy audio.m4a
  ```
- 使用阿里云百炼 CLI 转写长音频（默认 `fun-asr` 或 `*-filetrans` 异步长音频模型），保存完整 JSON：
  ```bash
  bl speech recognize --url audio.m4a --model fun-asr --language zh --out asr_raw.json
  ```
  执行前遵守 `bailian-protocol` 的版本检查与 Call attribution 约定。
- 从 `asr_raw.json` 解析句子级与词级时间戳（毫秒），与 `ffmpeg silencedetect` 能量低谷交叉比对，不单靠静音阈值切词。

## 3. 抬头看稿与画幅核验

- 对候选长停顿、疑似抬头找稿段，用 `ffmpeg` 按约 2 fps 抽取短片段连续帧，结合时间戳与发声判断是否属于无声找稿。
- 抽首帧、中段、尾帧核验实际画幅（竖屏 1080×1920 或横屏 1920×1080）与人物头顶位置，确定顶部两行标题的安全坐标，避免遮挡头发或额头。

## 4. 精确切点、1.1 倍速保音高与接缝防爆音

- 将保留区间 `[(s_i, e_i)]` 记录在 `edit_plan.json`，用 Python `fractions.Fraction` 精确计算每段在 1.1x 最终时间轴上的起止帧与时间戳，消除浮点累计误差。
- 视频侧用 `trim=start=...:end=...,setpts=(PTS-STARTPTS)/1.1`（并注意若原片为 VFR 或非整数帧率，统一输出恒定帧率 CFR 并在 `final_cues.json` 使用一致帧率）。
- 音频侧用 `atrim=start=...:end=...,asetpts=PTS-STARTPTS,atempo=1.1` 保持人声音高；相邻保留段在切口施加极短平滑过渡（如 15–25ms `afade` 或等时长微交叉淡化），避免剪口出现“咔哒”爆音，同时核验不吞掉相邻词起音或尾音。
- 若使用 `concat` 滤镜拼接多段，单条 `filter_complex` 过长时写入 `-filter_complex_script` 文件，避免 shell 参数超长或转义错误。

## 5. 顶部两行标题叠层与单帧预览

- 优先用 Pillow / PIL 或 `ffmpeg drawtext` 验证字体真实生效：检查本机「阿里妈妈东方大楷」（`Alimama DongFangDaKai`）字体文件路径，确认汉字无缺字、无回退到系统默认黑体。
- 用透明 PNG 标题图（与成片同分辨率，保留生成脚本与排版参数，不压平口播字幕）叠加到视频顶部是最稳定可控的方式：可精确控制两行字号、行距、浅黄色填充与双层纯黑无描边阴影（紧贴短偏移实阴影 + 柔和阴影）。
- 全片渲染前，先用 1 帧测试命令合成预览 PNG 并肉眼查看，确认位置、字号、字体、颜色、阴影和头顶避让全部达标后再启动正式渲染。

## 6. 渲染验证与常见问题

- 渲染完成后必须检查：
  1. `ffprobe` 核对分辨率、帧率、音视频流、时长是否与计划值一致（偏差控制在单帧/AAC 编码填充合理范围内）。
  2. `ffmpeg -v error -i output.mp4 -f null -` 确认整条视频完整可解码、无损坏帧。
  3. 抽取开场、中段、关键剪口前后、结尾的真实画面检查标题全程覆盖与画面正常。
  4. 检查音频响度、首尾无异常静音/截断、各剪口附近无能量突刺（爆音）或吞字。
- 明确向用户区分“波形/时间轴/抽帧核验”与“连续听审全片”，不得把抽查包装为全片人工听审。
