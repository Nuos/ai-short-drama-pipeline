# 角色设定图 · 每段一张合集首帧参考图 · 制作方法

> 目录：资产三类与命名 · 一 角色设定图（t2i） · 道具卡 · 场景空镜 · 选图与返工 · 二 每段合集首帧参考图（2×2 拼合） · 三 导出与自查 · 四 上传与提交 · 五 首帧图 = 静态头的来源 · 六 常见坑

生成前先备齐资产，再写提示词。**资产分三类，各出一类图**：角色设定卡（`card_<key>`）、道具卡（`card_<key>`）、场景空镜（`sc<X>_<name>`）。三类都用远端 t2i 生成，落盘项目 `assets/`，再按「每段一张」拼成合集图作为该段 i2v 的**首帧参考图**。

编号规则（**编号 = 提示词里的 `<Subject N>`，全程固定不重排**）：

| 编号段 | 内容 | 命名 |
|---|---|---|
| 1..R | 角色（按出场顺序） | `card_<key>` |
| R+1.. | 道具 | `card_<key>` |
| （不占编号） | 场景空镜 | `sc<X>_<name>` |

---

## 一、角色设定图（t2i）

### 1.1 提交参数

```python
fd = dict(prompt=CARD_TPL + "<角色描述>", mode="t2i", workflow="qimage", steps="25",
          ratio="16:9 横屏",            # 与成片画幅一致：横屏 16:9 / 竖屏 9:16
          project="<PROJECT>",
          tags="<片名>,角色卡,card_<key>")
r = requests.post(URL + "/api/submit", headers=H, data=fd, timeout=180)
```

- `/api/options` 里 t2i 可选 `zimage` / `qimage`；**实测 `qimage` + `steps=25` 出角色卡稳定**（约 38 秒/张）。
- `r2v` / `r2vt` 是**生视频**的参考模式，不是文生图，别用错。
- 提交后记 task id，轮询 `/api/tasks` 取 `result_file`，用 `/video/<urlencode(result_file)>?dl=1` 下载到 `assets/`。
- t2i 出的图**不会自动进 `/api/refs`**，后面靠首帧上传引用。

### 1.2 角色卡模板（双视角白底定妆照）

一张卡画一个角色，**不要做多人合照卡**：

```text
电影级角色定妆设定卡，扣像参考用。纯白无缝摄影背景（pure white seamless studio background，
no shadow，no gradient），一张图内并排呈现同一个角色的两个视角：
左侧为【半身正面特写】（head and shoulders，正面朝向镜头，五官清晰锐利，便于识别面容），
右侧为【四分之三侧面全身站姿】（full body，3/4 view，从头到脚完整展现服装、佩饰与体态）；
两个视角是同一张脸、同一套服装，完全一致。
8K，锐利对焦，干净均匀柔光，无戏剧投影。背景纯白。<STYLE>。角色：<角色描述>
```

要点：

- **左半身正面 + 右 3/4 侧面全身**：左格给模型认脸，右格给模型认全身服化道；少一个视角，后面就容易只对一半。
- **纯白无缝背景 + 中英双写**（`pure white seamless studio background`）：白底是后面拼合集图时 `contain` 不裁切、不脏边的前提。
- **"同一张脸、同一套服装，完全一致"** 必须写：模型常把两个视角画成两个人。
- 末尾追加**全片统一的 `<STYLE>`**（时代/介质/色彩/颗粒/镜头），所有角色卡、道具卡、场景图共用同一段，保证资产是一套片子。
- `<STYLE>` 里**不要写会召唤具体人物的词根**（如"戏曲化身段、浓妆"会把所有角色画成戏曲演员）；也不要写"画面内不出现任何文字、水印、编号、边框、分割线"以外的东西——**这句无文字约束每个模板都要带**，否则卡上会画编号/标题，拼图后又被模型抄进正片。

### 1.3 角色描述写什么

按固定顺序写死、只写**不可变外观**：

1. 年龄 + 身份 + 性别
2. 脸：肤色、脸型、眉眼、唇、胡须、眼神底色
3. 发型发饰：发式、簪/钗/巾/帽、鬓发
4. 服装：内层→外层→下装→鞋，写清**材质、颜色、款式、镶边**
5. 配饰/道具：披帛、腰带、葫芦、剑、书册、手部标记（蔻丹、颜料）
6. **默认姿态**（站姿前倾 / 抱书 / 发抖）——只写习惯性体态，**不要把剧情里的临时表情、动作写进设定卡**（那是分镜的事）。

写法参照（节选，可照抄句式）：

```text
二十三岁红衣长发女鬼，女性，艳丽到有点妖气的七十年代港片古装浓妆：脸白得略泛青、柳叶细眉、
上挑的黑色眼线、浓重腮红、朱红饱满的唇、眼波流转带得意；乌黑长发及腰全部披散、发顶偏一侧
簪一朵大红绢花与赤金步摇、耳垂一对赤金坠子；身穿大红对襟褙子（戏服式绸缎、领缘与袖口一道
金线绣边）、内衬朱红抹胸与曳地大红长裙，一条大红披帛绕在臂弯、腰束金色丝绦并垂下两条长穗；
指甲染深红蔻丹；身段妖娆、一手抬起作撩发状、下巴微抬。
```

### 1.4 道具卡模板

```text
电影道具设定图，扣像参考用。纯白无缝背景，单件物品居中、正面稍侧、占画面三分之二，
材质与颜料颗粒清晰，8K 微距锐利对焦，均匀柔光。<STYLE> 道具：<道具描述>
```

- 一物一卡（铜镜烛台、线装书册、方凳、长卷、毛笔、竹杖……），按剧情需要出。
- 道具有字的地方写"只作模糊墨迹、不可辨认具体字"（模型写具体汉字必崩）。
- 道具卡与角色卡共用 `card_` 前缀、按上表顺延编号，合集图里用**不同颜色的标注条**区分（角色深红、道具墨青）。

### 1.5 场景空镜模板（EMPTY SET）

每段要有"该段主场景"的一张空镜，**必须完全无人**：

```text
电影场景概念图，EMPTY SET 空镜，完全无人的摄影棚布景照：
画面中绝对没有任何人物、没有人脸、没有剪影、没有手、没有身体任何部位、没有画像里的人、没有雕像，
只有布景、家具、道具、灯光与雾（absolutely no people, no figures, no silhouettes, no faces, empty set only）。
<STYLE 去掉人物/妆造词根> 画面里没有任何人。场景：<场景描述>
```

- **关键词根要删**：给场景用 `<STYLE>` 时把"身段、浓妆、戏服"这类词根整段删掉（示例代码里用 `STYLE.replace(...)`），否则场景图会冒出穿戏服的人（实测混进过 5 张戏曲演员）。
- **中英双写空镜约束**：只写中文"无人"不够，必须带 `EMPTY SET / absolutely no people...`。
- **按机位出图**：同一场景不同机位/背景（正打、反打背景、门、侧景）各出一张，每张给独立名字（`scE_shelf`、`scD_stool`…），合集图里按该段镜头选对应那张。
- 场景描述写：空间结构 → 陈设道具 → 光源与方向 → 色调 → 构图/质感。

---

## 二、每段一张合集首帧参考图（2×2 拼合）

### 2.1 概念

**每段（`s1..sN`）单独拼一张合集图** = 「该段主场景空镜 1 张 + 该段出场的角色/道具卡（最多 3 张）」。这张图同时干两件事：

1. 作为 H3 的参考图：提示词里 `<Subject N>` 的服化道取自合集图里「编号 N」那一格；
2. 作为 i2v 的 `first_image` 上传：**它就是生成视频的第 1 帧**（所以每段片头会有几帧大片参考图残留，见第五节）。

先用一张 `SEG` 表把"每段用哪张场景、哪几个编号"写死（与分镜一一对应）：

```python
SEG = {"s1": ("A", [1, 2, 5]),
       "s2": ("A", [1, 2]),
       "s3": ("A", [1]),
       "s4": ("C", [1, 3]),
       ...}
```

**只放本段出场的编号**，别把全片所有卡都塞进去：多放一张卡 = 多喂一个角色词根，段尾容易把未出场的人召回来（多人群像回归）。2 格（场景+1 角色）或 3 格（场景+2 角色）都是常态。

### 2.2 版式规格

| 项 | 规格 |
|---|---|
| 成品尺寸 | **1920×1080**（= 2 列 × 960 × 2 行 × 540），与 16:9 成片一致 |
| 单格 | **960×540**，底部 **48px 标注条**，画面区 960×492 |
| 格子顺序 | 左上=场景（金框高亮），其余按编号升序从左到右、从上到下 |
| 场景格 | **cover 填满**（等比放大到盖满再居中裁切） |
| 角色 / 道具格 | **contain 完整不裁**（白底居中，留白保留） |
| 标注条颜色 | 场景 `(18,52,92)` 深蓝、角色 `(140,26,30)` 深红、道具 `(30,80,88)` 墨青 |
| 标注文字 | `编号 N · 角色名`（白色 28px 黑体），**编号必须与 `<Subject N>` 一致** |
| 不足 4 格 | 2 格→下排通栏片名带（深底 `(18,12,14)` + 金色楷体片名 + 副标）；3 格→第 4 格放片名块 |
| 格间接缝 | 画布底色 `(222,222,222)`，格内金框/色条边距 3px，自然形成 6px 缝隙 |

标注条与编号是**给模型看的**（对齐 `<Picture>` 编号用），画面里并不需要人读，所以提示词里必须明写"忽略编号数字、姓名文字、白底排版"。

### 2.3 拼合代码骨架（Pillow）

```python
GW, GH, BAR = 960, 540, 48            # 格宽 / 格高 / 标注条高
def contain(im, tw, th):               # 完整不裁
    s = min(tw / im.width, th / im.height)
    return im.convert("RGB").resize((int(im.width * s), int(im.height * s)), Image.LANCZOS)
def cover(im, tw, th):                 # 填满居中裁
    s = max(tw / im.width, th / im.height)
    im = im.convert("RGB").resize((int(im.width * s), int(im.height * s)), Image.LANCZOS)
    l, t = (im.width - tw) // 2, (im.height - th) // 2
    return im.crop((l, t, l + tw, t + th))

def make_cell(name, label, color, hi=False, mode="cover"):
    ph = GH - BAR                      # 画面区高 492
    c = Image.new("RGB", (GW, GH), (250, 250, 250))
    img = cover(Image.open(name), GW, ph) if mode == "cover" else contain(Image.open(name), GW, ph)
    c.paste(img, ((GW - img.width) // 2, (ph - img.height) // 2))
    d = ImageDraw.Draw(c)
    d.rectangle([0, ph, GW, GH], fill=color)                       # 底部标注条
    d.text((16, ph + 10), label, fill="white", font=font(28))    # 编号 N · 角色名
    if hi:                                                          # 场景格金框
        d.rectangle([3, 3, GW - 3, ph - 3], outline=(240, 200, 90), width=6)
    return c

def build(tag, scene, roles):          # canvas = 2×2 格；cells=[场景]+[角色/道具卡…]
    canvas = Image.new("RGB", (GW * 2, GH * 2), (222, 222, 222))
    cells = [make_cell(SCENE[scene][1], "场景 · " + SCENE[scene][0], (18, 52, 92), hi=True, mode="cover")]
    for n in roles:
        fn, lab, col = CARD[n]
        cells.append(make_cell(fn, lab, col, mode="contain"))
    for i, c in enumerate(cells):
        canvas.paste(c, ((i % 2) * GW, (i // 2) * GH))
    # 不足 4 格：len(cells)==2 时下排通栏片名带；==3 时第 4 格画片名块
    canvas.save("_qcf/ref_%s_comp.png" % tag)
```

字体：黑体 `simhei.ttf`（标注条）、楷体 `simkai.ttf`（片名块），Windows 自带；不存在时回退默认字体。

---

## 三、导出、压档与自查

拼好的 PNG 还要过一道"缩小 + 压到 ≤295KB"（远端读图/隧道超时保护），**每次重拼都要重压**：

```python
MAXKB = 295
im = Image.open(src).convert("RGB").resize((1920, 1080), Image.LANCZOS)
q = 92
while q >= 20:
    im.save(out_jpg, "JPEG", quality=q, optimize=True)
    if os.path.getsize(out_jpg) // 1024 <= MAXKB: break
    q -= 4
```

- 输出命名：`_qcf/ref_sN_comp.jpg`（提交用），`_qcf/ref_sN_comp.png`（母版）。
- **必出对照总表** `_qcf/refs_check.jpg`：把每段合集图缩成 360×202、按 4 列一行拼起来，一眼核对"每段场景/编号/标签"有没有配错。
- 逐张核对清单：
  1. 格子里的编号与 `SEG` 表、分镜里点名的 `<Subject N>` 一致；
  2. 该段用到的角色有没有漏放 / 未出场的有没有多放；
  3. 场景格是不是该段机位对应的那张空镜，且画面里没有人物；
  4. 角色格是白底、两张视角完整没被裁掉；
  5. 标签文字有没有溢出标注条（角色名过长就缩字号或改短名）。

---

## 四、上传与提交

### 4.1 一步 multipart 提交（推荐）

`first_image` 直接随 `/api/submit` 以 multipart 上传，**不要只填文件名**：

```python
fd = dict(mode="i2v", workflow="pih315", duration="6", resolution="540P",
          ratio="16:9 横屏", steps="4", upscale="1080P", seed="<SEED>",
          project="<PROJECT>", prompt=prompt, tags="<片名>,<段名>")
with open("_qcf/ref_s1_comp.jpg", "rb") as f:
    r = requests.post(URL + "/api/submit", headers=H, data=fd,
                      files={"first_image": ("ref_s1_comp.jpg", f, "image/jpeg")},
                      timeout=600)
tid = r.json().get("id")          # 200 才算提交成功，记下 id
```

### 4.2 先传再填名（备用）

`curl -H "Authorization: Bearer $H3_DIRECTOR_TOKEN" -F "file=@ref_s1_comp.jpg" $URL/api/upload`，返回 JSON 里的 `uploaded[0].name` 才是 `first_image_name` 的值；再 `data=fd` 纯表单提交。两种方式等价，multipart 省一步。

### 4.3 大小与失败排查

| 现象 | 原因 / 处置 |
|---|---|
| HTTP 400 `这个模式需要上传首帧图片` | 只填了 `first_image_name` 或把 t2i 的 `result_file` 直接当名字用 → 走 4.1 上传 |
| 提交超时 / 卡住 | 图超限：**首帧合集图 JPG ≤295KB**；单独传角色卡要 **<100KB**（如压到 576×1024 JPEG q88） |
| 轮询 `done` 后下载只有 207 字节 | 走错下载口：用 `/api/tasks` 取 `result_file` → `/video/<quote(result_file)>?dl=1`，并校验文件 >200KB |
| 报 `422 input new_sensitive` | 提示词/图上文字触发敏感词，按提示词写法调整后再提 |

---

## 五、首帧图 = 静态头的来源（合成时要补帧）

i2v 传的合集图就是视频第 1 帧，所以**每段片头必然有几帧参考图残留**（白底格、标注条、或角色卡→剧情交叉溶解的半透明残影）。这**不是瑕疵、不用重跑**，是固定工序：

- 逐段诊断该段静态头帧数 K（用「与首帧灰度差 + 绝对阈值」法，见 [qc-and-staticfix.md](qc-and-staticfix.md)），段头 `trim=start_frame=K` + `tpad=start=K` 原位补回，音频不动；各段 K 各不相同。
- 合集图元素越多、白底/金框越亮，段头越容易一眼看到"格子残影"→ 别为了让图好看往合集图里加花边、大字或亮色底；**白底角色格 + 深色标注条 + 深色场景格**是目前残留最不显眼的组合。
- 成片拼完后，**段与段拼接边界还要 0.1s 密集抽帧复查**一次（残影可能比阈值判定的 K 多出几帧）。

---

## 六、常见坑速查

| 现象 | 根因 | 解法 |
|---|---|---|
| 场景空镜里冒出穿戏服的人 | `<STYLE>` 里"戏曲化身段/浓妆"词根被具象化 | 场景模板里删掉人物/妆造词根，补中英双写 `EMPTY SET`，重提（换 seed 无效） |
| 角色卡两个视角不像同一个人 | 少了"同一张脸、同一套服装，完全一致" | 补这句后重提；仍不行换 seed |
| 角色卡/场景图上出现编号、标题字 | 模板没带无文字约束 | 每个模板末尾加"画面内不出现任何文字、水印、编号、边框、分割线" |
| 段尾突然多人群像并排 | 合集图放了本段未出场的角色卡 | `SEG` 表只列本段点名/出镜的编号；收尾镜走空镜 |
| 正片里人物服化道对不上卡 | 标签编号与 `<Subject N>` 错位；或合集图重拼后没更新标签 | 编号 = Subject 编号写死在 `CARD`/`SEG` 表里；改图必改表、改表必重出 `refs_check.jpg` |
| 合集图上传超时 / 400 | JPG 超 295KB | 自适应质量压档（92 起每档 -4 直到 ≤295KB） |
| 每段首帧残留好几种东西 | 合集图里放了亮色底/大标题块 | 片子内容越简单，首帧残留越少；参考图不是海报，别加装饰 |
| 单段 `Picture 1 是 <图片>` 怎么指 | 提示词里 `Picture 1` 指的就是 `first_image` 这张合集图 | 写"合集图【编号 N】"，summary 写"忽略卡上编号、姓名、白底排版、水印" |

> 注：封面底图是另一套方法（工笔白描、左侧留白、中英无文字禁令），见 [packaging-publish.md](packaging-publish.md)「封面底图提示词方法」，不要和这里的角色设定卡 / 合集首帧图混用。
