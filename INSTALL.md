# 安装与使用说明 · 真人历史短剧·H3整集生产线

SKILL 名称：`historical-drama-h3-episode-pipeline`
显示名：真人历史短剧·H3整集生产线

## 一、这是什么

把真人短剧（历史/古装/年代/宫廷权谋/港式喜剧）从台词做到发布件的端到端流水线。内含六条铁律（15秒分段、C20f 干净写法、镜头调度、双轨质检、段头补帧音频不剪、音量均衡）和六阶段工作流，以及 5 份参考 + 2 份示例。只沉淀方法与命令，**不含任何真实 token、域名、项目路径**（全部用环境变量/占位符）。

## 二、安装（在新电脑上）

1. 确认新电脑已安装 WorkBuddy（登录任意账号即可）。
2. 找到用户级 skills 目录：
   - Windows：`C:\Users\<你的用户名>\.workbuddy\skills\`
   - macOS/Linux：`~/.workbuddy/skills/`
   - 若 `.workbuddy` 或 `skills` 目录不存在，手动新建。
3. 把本包里的 `historical-drama-h3-episode-pipeline` **整个文件夹**解压到上述 `skills` 目录下，最终结构必须是：
   ```
   <skills目录>/historical-drama-h3-episode-pipeline/SKILL.md
   <skills目录>/historical-drama-h3-episode-pipeline/references/...
   <skills目录>/historical-drama-h3-episode-pipeline/examples/...
   ```
   ⚠️ 不要只把 SKILL.md 一个文件丢进去，references/examples 是配套的，缺失会导致细节查不到。
4. **重启 WorkBuddy**（文件夹式 skill 需重启后加载生效）。
5. 验证：重启后在 skill 列表里应能看到「真人历史短剧·H3整集生产线」；或直接说触发词（见下）看是否被路由到本 skill。

> 这是用户级 skill，装一次对这台电脑所有项目生效；不需要每个项目都装。若要限制到单个项目，把文件夹放到 `<项目>/.workbuddy/skills/` 下（项目级，仅该项目可见）。

## 三、怎么触发使用

在对话里直接描述任务，命中任一触发词即可（无需手写 `@skill:`）：

- 触发词示例：`真人历史短剧`、`宫廷权谋短剧`、`整集生产`、`15秒分段`、`分段生成再拼接`、`串台修复`、`人物重复/分身修复`、`静态帧/静帧`、`段头补帧`、`双轨质检`、`音量均衡`、`封面首帧`、`发布件`、`H3 整集`、`episode pipeline`

也可以显式调用：`@skill:historical-drama-h3-episode-pipeline`。

触发后按提示给出：剧本/台词（每句归属到明确说话人）、集数与单集时长、画幅（16:9/9:16）、角色设定卡、远端生成参数、成片规格。skill 会按阶段 1–6 推进，信息不足时用合理默认，不中断。

## 四、新电脑需要准备的运行环境（重要）

skill 只写方法，实际跑流水线依赖这些外部条件；新电脑要产出成片，须满足：

1. **远端生成台**：本流程用远端 H3 生成（图生视频）。远端服务（本地 ComfyUI + 手机网页控制台 + 公网隧道）的搭建方法参见公开仓库 `comfy-remote-console-skill`（https://github.com/pixelaigc/comfy-remote-console-skill）。需能访问该远端服务，并设置两个环境变量（token 不写死在文件里）：
   - `H3_REMOTE_URL`：远端地址，如 `https://<你的域名或IP>`
   - `H3_DIRECTOR_TOKEN`： Bearer 鉴权 token
   - Windows 临时设置：
     ```powershell
     $env:H3_REMOTE_URL="https://<你的远端地址>"
     $env:H3_DIRECTOR_TOKEN="<你的token>"
     ```
     永久设置：系统属性 → 环境变量 → 新建用户变量。
   - macOS / Linux（zsh）临时设置：
     ```bash
     export H3_REMOTE_URL="https://<你的远端地址>"
     export H3_DIRECTOR_TOKEN="<你的token>"
     ```
     永久设置（写入 ~/.zshrc 后 `source ~/.zshrc`，并重启 WorkBuddy 让 GUI 进程读到）：
     ```bash
     echo 'export H3_REMOTE_URL="https://<你的远端地址>"' >> ~/.zshrc
     echo 'export H3_DIRECTOR_TOKEN="<你的token>"' >> ~/.zshrc
     source ~/.zshrc
     ```
     验证：`curl -sS -H "Authorization: Bearer $H3_DIRECTOR_TOKEN" "$H3_REMOTE_URL/api/health"`，返回非 `need_login` / 非 1033 即鉴权与隧道正常。
   - 注意：token 只放环境变量，不要写进 skill 目录、聊天记录或代码仓库；远端地址就是部署那台 H3 生成台的地址（如 cloudflared 隧道地址），token 由该服务签发，没有就先去把远端搭起来。
   - 若新电脑不连这台远端，需自行准备等价的生成服务，并按 `references/remote-api.md` 的参数基线适配。
2. **本地 Python 依赖**：`requests`、`faster-whisper`（离线 ASR 质检用）、`Pillow`（拼图/封面用）。ffmpeg 命令行需在 PATH 中。
   ```bash
   pip install requests faster-whisper pillow
   ```
3. **ffmpeg / ffprobe**：转码、抽帧、concat、补帧都依赖它，需能用命令行调用。
4. **角色设定卡与首帧参考图**：生成前需先用远端 t2i 出角色设定卡/道具卡/场景空镜，再每段拼一张 2×2 合集图作为 i2v 首帧上传（详见 `references/asset-setup.md`）。

> 如果只是想在别的电脑上"看懂/复用方法论"（不实际生成视频），则第 4 节都可跳过，装好 skill 直接问它方法即可。

## 五、目录结构

```
historical-drama-h3-episode-pipeline/
├── SKILL.md                              主文件：六条铁律 + 六阶段 + 完成标准
├── README.md                             项目介绍 + 快速开始
├── INSTALL.md                            本文件
├── LICENSE                               MIT
├── assets/                               README 配图
├── references/
│   ├── asset-setup.md                     角色设定图（t2i 双视角模板）、道具卡、场景空镜、每段 2×2 合集首帧参考图
│   ├── c20f-prompt-writing.md             H3 七段结构、C20f 写法、镜头调度、构图（脸优先）、全剧运镜多样性、场景指定
│   ├── qc-and-staticfix.md                双轨质检、静态头诊断(与首帧差绝对阈值)、段头补帧命令、截尾
│   ├── remote-api.md                      远端提交/下载/轮询/取消、参数、参考图、健康检查
│   └── packaging-publish.md               字幕/音量均衡/合并/片尾/封面首帧/发布终检/回滚
└── examples/
    ├── before-after.md                    V1 证件照 vs V2 镜头调度、好坏提示词对比
    └── known-pitfalls.md                  串台/双人物/静帧/下载失败/偏音等踩坑与解法
```

## 六、常见问题

- **重启后在 skill 列表看不到**：确认文件夹层级正确（SKILL.md 必须在 `skills/<目录名>/` 下，不能多套一层），且 frontmatter 的 `name` 与目录名一致（本包均为 `historical-drama-h3-episode-pipeline`）。再次重启 WorkBuddy。
- **触发了但说没有 references 细节**：安装时漏拷了 references/examples 文件夹，补齐后重启。
- **生成报 need_login / 530 / error 1033**：远端隧道或鉴权问题，见 `references/remote-api.md` 健康检查小节；先确认远端机器上 cloudflared 在运行（Windows 路径启动），别硬提交。
- **ASR 相似度假低分**：faster-whisper 小模型偶发繁体输出（這/沒/為），比对前需做繁简归一化，否则良品率被低估。
- **拼接处仍有静态图**：静态头诊断必须用「与首帧差的绝对阈值」（<6 判静态，运动帧 >38），不能用相邻帧差相对阈值；深色设定卡需另加目视抽查。详见 `references/qc-and-staticfix.md`。
