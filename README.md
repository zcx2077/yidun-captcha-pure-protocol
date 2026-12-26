# 网易易盾验证码纯协议与点选识别（文字点选 / 图标点选 / 滑块 / 无感）

> 易盾验证码的纯 Python 协议还原与本地识别：不依赖浏览器，不依赖 Node / JS 引擎，不接第三方打码。覆盖 **type=3 文字点选、type=7 图标点选、type=2 滑块拼图、type=5 无感验证**，并提供单文件 HTTP 服务。

**关键词 / Keywords**：`易盾` · `网易易盾` · `NetEase Yidun` · `Yidun CAPTCHA` · `文字点选` · `图标点选` · `点选验证码` · `word click` · `icon click` · `click captcha` · `type=3` · `type=7` · `滑块拼图` · `无感验证` · `轨迹建模` · `设备指纹` · `OpenCV` · `OCR` · `pure Python`

## 如果你正在遇到这些问题

- 易盾文字点选明明识别到了字，提交还是 `result=false`，或者点选顺序总对不上
- 文字点选点位容差很小，偏几个像素就整题失败
- 图标点选的图例很小、背景复杂、还有诱饵图标；图例掩膜总是被背景污染
- 图标点选拟合分忽高忽低，不知道是识别错还是候选池被诱饵挤掉
- 滑块拼图识别对了仍然不过：上报轨迹的统计特征和真人差一个量级
- 无感 / 滑块带对了参数却静默降权：指纹里的 host 和业务加载页不一致
- 拉题一会儿正常、一会儿返回空；同一题型时段还会变
- `/check` 通过拿到的 `validate`，业务端校验接口不认

## 做了什么

### 1. 协议层：纯 Python 还原

- 纯 Python 实现易盾初始化、设备指纹、拉题、提交与 `validate` 封装全链路；自研对称加密内核与指纹链，不依赖浏览器 / Node / JS 引擎。
- 设备种子、业务 host、请求上下文三者对齐；解决“参数都对但被静默降权”的环境一致性问题。
- 区分 `error=0` 但 `result=false` 的静默降权与明确报错，用单变量对照定位是识别、轨迹还是指纹问题。
- 封装业务端需要的 `validate` 格式，减少“验证码服务过了、业务校验不认”的最后一公里问题。

### 2. 易盾文字点选（type=3）

- 识别链路：OCR 召回 + 字符中心热图检测 + 单字分类辅助打分 + 全局指派；按提示字序输出坐标。
- 轨迹链路：点击顺序、点击间隔、鼠标移动采样折算、停顿与微抖，按真人会话统计特征生成；修复旧版“把点击点当轨迹、事件数少两个量级”的明显机器特征。
- 纯 Python 协议 + 本地识别，单题端到端约 **1.0–1.1s**。

### 3. 易盾图标点选（type=7）

- 识别链路：图例区域分割与背景估计 → 多尺度 / 多角度 / 镜像模板匹配 → 物理生成模型 R² 精修 → 全局指派。
- 纯 OpenCV + numpy，**不需要训练权重**；对图例顶满、浅底 / 深底、背景污染分别做了掩膜修正。
- 三个点按图例点击顺序输出，每个点附 R² 置信分，低于阈值时能定位是哪个点出了问题。
- 单题解算约 **0.35–1.0s**，端到端约 **0.7–1.9s**。

### 4. 滑块拼图（type=2）与无感验证（type=5）

- 滑块：纯 Python 还原上报结构、缺口识别与轨迹生成；对齐纵向轨迹方差、停顿、采样密度等统计特征后通过真实校验。
- 无感：自研加密内核 + 设备指纹链 + 动态令牌，纯算跑通，不依赖浏览器。
- 两者与点选题共用同一套设备指纹与校验封装。

### 5. 服务化

- 单文件 HTTP 服务：`POST /pass` 一次完成「拉题 → 识别 → 生成轨迹 → 校验 → 返回业务 validate」。
- **按服务端下发的题型自动分流**：type=3 走文字点选，type=7 走图标点选，type=2 走滑块；业务端不需要写死题型。
- 另有 `POST /solve` 纯识别、`POST /wrap_validate` 验证值封装、健康检查；支持按请求传代理、CPU / GPU 均可运行。

## 实测结果

| 题型 | 结果 | 耗时 | 说明 |
|---|---|---|---|
| 易盾图标点选（type=7） | 官方试用入口 **55/56 = 98.2%**；某登录场景 **23/23**；人工真值 4/4 | 解算 0.35–1.0s，端到端 0.7–1.9s | 纯 OpenCV + numpy，无权重；点位容差约 ≥10px |
| 易盾文字点选（type=3） | 单投约 **50%–83%**（随题目难度与额度状态波动）；某找回密码整链 4/4 业务回执成功 | 端到端 ~1.0–1.1s | 识别 + 轨迹 + validate 封装；点位容差约 4–8px |
| 易盾滑块拼图（type=2） | 已打通 | 端到端 ~1.7s | 轨迹统计特征对齐后通过，缺口小样本误差 ≤3px |
| 易盾无感（type=5） | 连跑 5/5 | 毫秒级纯算 | 纯 Python 指纹与加密链 |

## 已知边界

- **type=6 障碍躲避**未支持；服务端实际下发 3/7 以外的题型时会明确返回 `stage=type`，不会硬猜。
- 文字点选的点位容差很紧，单投不是 100%；默认保持单投不重试，避免用重试掩盖识别问题。
- 图标点选在低对比度、强诱饵、图例被背景干扰时 R² 会下降；某点 R² 明显偏低时通常是候选池被诱饵挤掉。
- 同一 captchaId 有拉题频率额度，高频会返回空题或变慢；需要降频或换出口。
- 业务站可能按时段切换题型；这里只支持文字点选、图标点选、滑块拼图与无感，不支持题型不硬解。
- 这里只记录思路、架构与指标，**不公开核心代码、密钥、设备种子、接口参数和可直接复用的成品**。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 极验纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：易盾点选识别、图例掩膜与模板匹配、轨迹统计特征、设备指纹一致性、题型分流与失败样本分析
- 不公开：核心实现代码、密钥、设备种子、接口参数、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Pure-Python protocol restoration and local recognition for NetEase Yidun CAPTCHA — no browser, no Node / JS engine, no third-party solving service. Covers **type=3 word click, type=7 icon click, type=2 slider puzzle, and type=5 invisible verification**, with a single-file HTTP service.

**Keywords**: `Yidun` · `NetEase Yidun` · `Yidun CAPTCHA` · `word click` · `icon click` · `click captcha` · `type=3` · `type=7` · `slider puzzle` · `invisible captcha` · `trajectory modeling` · `device fingerprint` · `OpenCV` · `OCR` · `pure Python`

### Problems this work addresses

- Word click is detected correctly but still returns `result=false`, or the click order is wrong
- Word-click point tolerance is tiny — a few pixels off fails the whole challenge
- Icon-click legends are small, backgrounds are busy, and decoy icons exist; the legend mask gets polluted by background
- Icon-click fit scores fluctuate; hard to tell whether recognition is wrong or the candidate pool was crowded out by decoys
- Slider puzzle is solved correctly but still fails: reported trajectory statistics differ from real users by an order of magnitude
- Invisible / slider requests carry the right parameters but are silently down-ranked: fingerprint host does not match the business page host
- Challenge fetching works intermittently and returns empty at times; the challenge type can change by time window
- `/check` returns a `validate` the business verification endpoint does not accept

### What I did

#### 1. Protocol layer: pure Python

- Pure-Python implementation of Yidun initialization, device fingerprint, challenge fetch, submission, and `validate` wrapping; self-implemented symmetric encryption core and fingerprint chain, with no browser / Node / JS engine dependency.
- Aligned device seed, business host, and request context; fixed the environment-consistency issue behind "all parameters look right but the request is silently down-ranked".
- Separated silent down-ranking (`error=0` with `result=false`) from explicit errors, using single-variable comparisons to locate whether recognition, trajectory, or fingerprint is at fault.
- Wrapped the `validate` format expected by business endpoints, closing the last-mile gap between captcha success and business acceptance.

#### 2. Yidun word click (type=3)

- Recognition: OCR recall + character-center heatmap detection + single-character classifier auxiliary scoring + global assignment; outputs points in prompt order.
- Trajectory: click order, click intervals, mouse-move sampling, pauses and micro-jitter generated to match real-session statistics; fixed the old machine-like pattern of "using click points as movement and reporting an event count two orders of magnitude too small".
- Pure-Python protocol + local recognition, about **1.0–1.1s** end to end per challenge.

#### 3. Yidun icon click (type=7)

- Recognition: legend region segmentation and background estimation → multi-scale / multi-angle / mirrored template matching → physics-based generative model R² refinement → global assignment.
- Pure OpenCV + numpy, **no trained weights required**; mask fixes for legends filling the cell, light / dark backgrounds, and background contamination.
- Three points output in legend click order, each with an R² confidence score, so a low-score point can be traced directly.
- About **0.35–1.0s** solving and **0.7–1.9s** end to end per challenge.

#### 4. Slider puzzle (type=2) and invisible verification (type=5)

- Slider: pure-Python reconstruction of the report structure, gap detection, and trajectory generation; passes real verification after aligning vertical variance, pauses, and sampling density.
- Invisible: self-implemented encryption core + device fingerprint chain + dynamic token; runs in pure Python with no browser.
- Both share the same device fingerprint and validation wrapping as the click challenges.

#### 5. Service layer

- Single-file HTTP service: `POST /pass` performs "fetch challenge → recognize → generate trajectory → submit → return business validate" in one call.
- **Auto-dispatch by the type issued by the server**: type=3 word click, type=7 icon click, type=2 slider; callers do not need to hard-code the type.
- Also provides `POST /solve` for pure recognition, `POST /wrap_validate` for validation wrapping, and health checks; per-request proxy is supported, and it runs on CPU or GPU.

### Results

| Challenge type | Result | Time | Notes |
|---|---|---|---|
| Yidun icon click (type=7) | Official trial endpoint **55/56 = 98.2%**; a login scenario **23/23**; human-labeled ground truth 4/4 | solve 0.35–1.0s, end to end 0.7–1.9s | Pure OpenCV + numpy, no weights; point tolerance about ≥10px |
| Yidun word click (type=3) | Single attempt about **50%–83%** (varies with difficulty and quota state); 4/4 full-chain business acceptances in a password-recovery scenario | end to end ~1.0–1.1s | Recognition + trajectory + validate wrapping; point tolerance about 4–8px |
| Yidun slider puzzle (type=2) | Working | end to end ~1.7s | Passes after trajectory statistics alignment; small-sample gap error ≤3px |
| Yidun invisible (type=5) | 5/5 consecutive runs | millisecond-level pure calculation | Pure-Python fingerprint and encryption chain |

### Known limits

- **type=6 obstacle avoidance** is not supported; if the server issues a type other than 3/7, the service returns `stage=type` instead of guessing.
- Word-click point tolerance is very tight, so single-attempt success is not 100%; single attempt without retries is the default to avoid hiding recognition issues behind retries.
- Icon-click R² drops under low contrast, strong decoys, or a polluted legend; a notably low R² point usually means decoys crowded out the true candidate.
- Each captchaId has a challenge-fetch quota; high frequency yields empty challenges or slower responses, so lower the rate or rotate egress.
- Business sites may switch challenge types by time window; only word click, icon click, slider puzzle, and invisible are supported here.
- Only approach, architecture, and metrics are documented here; **core code, keys, device seeds, endpoint parameters, and ready-to-use end products are not published**.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: Yidun click recognition, legend masks and template matching, trajectory statistics, device fingerprint consistency, type dispatch and failure sample analysis
- Not shared: core implementation code, keys, device seeds, endpoint parameters, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
