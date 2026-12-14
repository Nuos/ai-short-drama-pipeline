# 远端生成台 · 提交/下载/轮询/踩坑

> 鉴权 token 与地址由环境变量提供（`H3_DIRECTOR_TOKEN`、`H3_REMOTE_URL`），不写死在脚本或文档里。

## 参数基线（本项目已验证）

- workflow: `pih315`（非 Turbo 标准模型更稳）
- mode: `i2v`（图生视频，带集合参考图）
- duration: `5`（单镜单元）或 `15`（整集分段）；远端支持档位 `4/5/6/8/10/12/15/20/25/30`
- resolution: `540P`，steps: `4`，upscale: `1080P`
- ratio: `16:9 横屏`（或目标比例）
- seed: 每段固定一个；**不要靠拉开 seed 数值解决串台**（已证伪，数值距离与画面差异无相关性）

## 健康检查（提交前必做）

```python
import os, requests
URL = os.environ['H3_REMOTE_URL'].rstrip('/')
H = {'Authorization': 'Bearer ' + os.environ['H3_DIRECTOR_TOKEN']}
for p in ['/api/health', '/api/options', '/api/tasks?limit=1']:
    r = requests.get(URL + p, headers=H, timeout=25)
    print(p, r.status_code, r.text[:150])
```

- 隧道断时表现：health 返回 `need_login`（无 token）或 `error code 1033`，submit 返回 **HTTP 530 Cloudflare Tunnel error**。此时不要硬提交，先让远端机器确认 cloudflared 在运行（Windows 路径启动）。
- MCP 提交工具可能未配 base URL；脚本里用 curl/requests 直连更可靠。

## 提交任务

```python
fd = dict(mode='i2v', workflow='pih315', duration='15', resolution='540P',
          ratio='16:9 横屏', steps='4', upscale='1080P', seed='123456',
          first_image_name='<PROJECT>/<集合图文件名>', project='<PROJECT>',
          prompt=<提示词全文>, tags='...')
r = requests.post(URL + '/api/submit', headers=H, data=fd, timeout=90)
```

- `422 input new_sensitive`：提示词触发敏感词，按用户规则改写法/换 seed 重试，不要反复空提交。
- 提交后记录 task id，立即起后台轮询脚本，期间并行准备质检/合成脚本。

## 轮询与下载（关键：下载路径别写错）

```python
# 轮询任务状态
tasks = requests.get(URL + '/api/tasks?limit=300', headers=H).json()
# 找到 id 对应项取 result_file，状态 done

# 下载：正确路径是 /video/{result_file}?dl=1
from urllib.parse import quote
subprocess.run(['curl','-sS','-L','-m','900','-o',local,
                URL + '/video/' + quote(result_file) + '?dl=1'] + HDR, check=True)
```

- ❌ `/api/task/{id}/download` → 返回 404 + 207 字节 HTML（曾误判为"下载完成"）。
- ✅ `/api/tasks` 取 `result_file` → `GET /video/{urlencode(result_file)}?dl=1`。
- 下载后校验文件大小（几十 MB 级）；只有 207 字节说明下错，按正确路径重下。
- 网络抖动可能中断单个文件，单独重试即可。

## 取消任务

```python
requests.post(URL + '/api/task/%s/cancel' % tid, headers=H, timeout=30)
```

任务已结束时 cancel 会提示已结束，属正常，不影响重新提交新版。

## 参考图

`/api/refs` 返回项目库列表；确认 `first_image_name` 指向的集合图在远端存在再提交（生成成功过说明图在）。集合图只作外观/场景参考，提示词里明确要求忽略卡上编号、姓名文字、白底排版、水印。

**集合参考图（2×2）做法**（多角色/多场景段常用）——**完整制作方法（角色设定卡模板、拼合规格、压档、上传）见 [asset-setup.md](asset-setup.md)**，此处只列接口要点：
- 把 4 张角色设定卡 / 场景图拼成 2×2 一张合集图，提示词里 `<Picture N>` 与合集格一一对应；
- 合集图转 JPG 并压到 **≤295KB** 再以 multipart `first_image` 上传（超限会被拒或经隧道超时），返回的 `uploaded[0].name` 作 `first_image_name`；
- 查看远端可用档位：`GET /api/options`（含 durations `4/5/6/8/10/12/15/20/25/30`、workflow 列表）。

## 【新坑 2026-12】角色卡生成（t2i）与首帧上传

远端支持文生图做角色设定卡：`mode='t2i', workflow='qimage', steps='25', ratio='16:9 横屏'（与成片一致）, project, tags, prompt`，约 38 秒出图，返回 task id，轮询 `/api/tasks` 取 `result_file` 下载。`/api/options` 里 t2i 可选 `zimage`/`qimage`；**模板与写法见 [asset-setup.md](asset-setup.md)**。

**i2v 的首帧图必须真实上传，不能只填文件名**：
- 曾试图把 t2i 的 `result_file` 直接当 `first_image_name` 提交 i2v → HTTP 400 `这个模式需要上传首帧图片`。
- 正确做法：`curl -H "Authorization: Bearer $TOKEN" -F "file=@角色卡.jpg" $URL/api/upload`，返回 JSON 里的 `uploaded[0].name` 才是 `first_image_name`。
- **上传大图会超时**：3.2MB PNG 走 Cloudflare 隧道 60 秒超时。先把角色卡本地压缩到 <100KB（576×1024 JPEG q88，用 PIL）再传，秒回；i2v 首帧/合集图上限约 JPG ≤295KB。
- t2i 生成的图**不会自动进入 /api/refs 列表**；i2v 靠上传返回的 name 引用，不靠 refs。

**下载路径**：skill 原文 `/video/{result_file}?dl=1` 实测有效，用 `curl --get --data-urlencode "dl=1"` 拼参数（result_file 含中文时）。

## 【新坑 2026-12】画面内嵌文字（模型写汉字必崩）

让视频模型在画面里写具体汉字（如血书「燕贼篡位」）几乎必然生成乱码（实测写成「奋锋手」）。这是提示词结构问题，不是 seed 问题：
- 正确写法：提示词只描述**书法的力度与动势**（笔锋纵横、血色墨痕、飞白、飞溅墨点），明确"四字内容由后期字幕叠加，画面只给笔势"。
- 关键台词用双语字幕层叠加呈现，不让模型画字。
- 剧情类道具上的文字（诏书、横幅、血书）一律走这条规则。
