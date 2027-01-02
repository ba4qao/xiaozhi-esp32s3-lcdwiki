# 小智 · ESP32-S3 自研固件（BA4QAO）

> 基于 [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) v2.7.0 二次开发，现在支持两块板：
> - **2.8 寸 LCDWiki ES3C28P**（240×320 ILI9341V · ES8311 · 16MB Flash / 8MB PSRAM）——全功能验证过
> - **4.0 寸 全动 ES3C40P**（320×480 ST7796S · FT6336U 触摸 · ES8311）——同一套界面按屏等比放大
>
> 做了三件原厂固件没做的事：**能看天气万年历的待机页**、**能免费点歌还能放歌时语音切歌（歌词不串歌）**、**网页配置 + 开机自动查更新**。

- **[点这里网页一键刷机](https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/)**（GitHub Pages 固定入口，地址不再变；页面上先选 2.8 寸 / 4.0 寸，按钮自动切到对应固件）
- 开机自动检查新固件 → 屏幕弹窗「立即更新 / 稍后再说」，下载进度就在弹窗里显示
- 配置页内置「固件更新」模块，也能手动检查、手动升级

<img src="https://aka.doubaocdn.com/s/IKWww9S05U" width="240" alt="待机页">

**当前版本 v1.1.2（2027-01-02）**：**① 点「立即更新」终于真的能升级了**——OTA 从 `esp_https_ota` 换成自写的 `esp_ota_begin/write/end` + HTTP `Range` **断点续传**，CDN 在 70% 处掐断长连接（`data read -1`）时会从已写入的字节接着下，最多续 8 段，实测 1.1.2 → 1.1.1 版本号真的变了；**② 更新弹窗重排**，说明区按字体行高整行截断、强制裁剪，绿色按钮不再被长文案压出框，点「立即更新」也不再消失；**③ 万年历在线源统一为极速数据「黄历查询」**（1900–2100 年、免费 100 次/天），不填 appkey 就走离线算法——聚合数据的老黄历只做到 2025 年，查 2026 及以后必然返回 217701 无数据，已从固件里彻底移除；**④ 音乐页彩色音柱改成真律动**，读音频侧 12 段实时能量（Goertzel），并按控件真实像素几何铺满，2.8 / 4.0 两块屏都自适应。**升级只写 app 分区，WiFi、Key、城市、账号全部保留**。

---

## 一、功能清单

| 分类 | 功能 |
| --- | --- |
| 待机页 | 时分秒（窄体大数字：时分 72px / 秒 30px，时白分橙秒红，三组大间隔整组居中）、年月日 + 星期、农历（含干支/生肖）、节假日胶囊（当前节日优先，过了自动切下一个）+ 倒计时与放假区间、宜 / 忌（滚动显示）、城市 + 空气指数圆章 + AQI 等级、天气图形、温度/湿度竖条贴屏幕最下沿（湿度一组靠右）、顶栏 WiFi / IP 胶囊 / 电池图标+百分比整体靠右、节假日胶囊粉色+白字 |
| 语音 | 唤醒词「你好小智」直接对话，**不用点屏幕**；唤醒词可改成任意拼音 |
| 音乐 | 对讲机式点歌：说「播放薛之谦的歌」放整个歌手歌单，说「播放歌曲」随机推荐；支持歌词（**只认同名同歌手，对不上就显示暂无歌词，绝不串歌**）、按音频能量真律动的彩色音柱、`下一首` / `停止播放` / `大点声` **本地离线口令**（不联网也能识别） |
| 对话 | 唤醒后对话框显示「我说的话 / 小智的回复」聊天记录 |
| 配置 | 网页后台（直接输设备 IP，80 端口）；WiFi 扫描选网、城市只填城市名自动算经纬度、唤醒词、电池分压比、点歌、**画面方向（正常 / 180° 倒装）**、**固件更新**；整页用通栏分组面板（左侧彩色区分条 + 固定两列等宽字段，控件统一 40px 高） |
| 更新 | 开机自动查 `version.json`，有新版弹窗，**弹窗里直接显示下载进度条**（不跳页面）；配置页可手动检查 / 升级；OTA 写入另一个 app 分区，中途断线自动续传，失败不影响旧版本 |

---

## 二、板型

| 板子 | 屏幕 | 触摸 | 选哪个型号 | 状态 |
| --- | --- | --- | --- | --- |
| LCDWiki **ES3C28P** / NRL 伴侣同构 | 2.8" 240×320 ILI9341V | FT6336G | 2.8 寸 | 全功能实机验证 |
| 全动 **ES3C40P**（Quandong 4.0） | 4.0" 320×480 ST7796S | FT6336U | 4.0 寸 | 编译通过，界面与音柱已按本屏像素自适应 |

4.0 寸的界面不是「另写一套」，而是把 2.8 寸的 240×320 设计稿按屏幕实际分辨率**等比换算坐标**（字号保持像素尺寸不放大，两种屏 PPI 接近，视觉大小一致），所以两边版式完全一样，改一处两边都生效。

**4.0 寸需要留意的点**（`main/boards/ba4qao-es3c40p/config.h`）：
- 功放使能 IO1：原厂资料写的是**低电平使能**，这里先按高电平使能配；如果刷完放歌没声音，把 `AUDIO_CODEC_PA_PIN` 改成 `GPIO_NUM_NC` 再试
- 电池检测：原厂没公开 4.0 寸的 ADC 引脚，暂时沿用 2.8 寸的 GPIO9，电量百分比可能不准
- 触摸：FT6336U 仍按 0x38 地址

> 1.0.7 已修：4.0 寸待机页湿度「跑」到屏幕中间的问题——湿度那一组的 y 偏移原来写成了绝对像素（`lv_obj_align(..., 294)`），没跟屏幕高度一起换算，320×480 上就被放到了 61% 高度。现在改用 `SYp(294)`，温度和湿度回到最底部同一行。

---

## 三、界面预览（2.8 寸实机截图）

| 待机页（天气 + 万年历） | 音乐播放页（歌词 + 彩色音柱） |
| --- | --- |
| <img src="https://aka.doubaocdn.com/s/IKWww9S05U" width="240"> | <img src="https://aka.doubaocdn.com/s/lWpAd0CyUk" width="240"> |

| 网页配置页（通栏面板 · 卡内两列） | 开机发现新固件 / 更新弹窗（v1.1.2 实拍） |
| --- | --- |
| <img src="https://aka.doubaocdn.com/s/HCBKmPuATl" width="420"> | <img src="https://aka.doubaocdn.com/s/7tMddrndTp" width="240"> |

> 前两张截图由固件自带的 `/shot` 接口从屏幕上直接抓取（240×320 → 放大 2 倍），不是 P 图；配置页截图是浏览器直接打开设备 IP 抓的。
> 配置页这张是通栏面板实机截的，Key / 城市 / WiFi 名做了打码，别人刷完看到的是**空白输入框**，各填各的。

---

## 四、刷机（三种方式，选一种）

### 方式 1：网页一键刷（推荐，全新板子也能刷）

**刷机页地址（固定入口，永久有效）：<https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/>**

> 由 GitHub Pages 托管 `main` 分支的 `/docs` 目录，**地址以后不会变**；每次发版只更新 `docs/manifest.json`（2.8 寸）、`docs/manifest40.json`（4.0 寸）里的 app 路径与版本号。

1. 电脑用 **Chrome / Edge** 打开刷机页
2. 先选板子：**2.8 寸** 或 **4.0 寸**（页面会自动把刷机按钮切到对应固件）
3. 用 **USB-C 数据线**把板子插到电脑（不是充电线）
4. 点按钮 → 选 `USB 串行设备 (COMx)` → 点「开始刷机」，等进度 100%，板子自动重启

> 页面用的是 [ESP Web Tools](https://esphome.github.io/esp-web-tools/)，会按分区写入 bootloader / 分区表 / app / 资源包，**不需要装 ESP-IDF**。按钮与状态文字已换成中文。

### 方式 2：命令行（已经装了 ESP-IDF 的人）

```bash
# 2.8 寸：app 用 2.8 的 bin；4.0 寸换成 4.0 的 bin，其余四个文件两块板通用
esptool.py --chip esp32s3 -p COM6 -b 921600 write_flash \
  0x0      bootloader.bin \
  0x8000   partition-table.bin \
  0xd000   otadata.bin \
  0x20000  xiaozhi-app.bin \
  0x800000 assets.bin
```

### 方式 3：已经跑了老版本 → 直接 OTA

配置页 →「固件更新」→「检查更新」→ 有新版就点「立即更新」；或者等下次开机自动弹窗。
（2.8 寸查 `fw/version.json`，4.0 寸查 `fw/version40.json`，两边不会互相刷错固件。）

---

## 五、第一次上手

1. 刷完开机，屏幕顶栏会显示 **设备 IP**（例如 `192.168.31.12`）
2. 手机 / 电脑连同一个 WiFi，浏览器直接输入这个 IP（**不用加端口**）→ 打开配置页
3. 依次填：
   - **WiFi**：点「扫描附近」选自己的路由器，填密码
   - **天气**：填城市名（例如 `扬州`），经纬度留空 → 设备自己调 GeoAPI 解析
   - **和风天气 Key**：见下一节
   - **唤醒词**（可选）：拼音，空格分隔，例如 `ni hao xiao zhi`
4. 点「保存并重启设备」

> 也可以直接对设备说「把城市改成南京」「把唤醒词改成你好小豆」，设备会自己改配置并回答你。

### 画面方向

配置页「显示与外观」面板里的「画面方向」：

- **正常（默认）**：屏幕朝上
- **180° 倒装**：上下翻转，适合外壳装反 / 想换个方向摆
- 选完点「保存并重启设备」生效，**触摸坐标会跟着一起翻转**，不用另调
- 也可以在板子上长按 BOOT 键循环切方向，一样会存进设备

### 固件里不带任何人的账号和数据（重要）

**出厂固件是「干净的」**，里面没有作者的：

| 不带的东西 | 存在哪 | 谁填 |
| --- | --- | --- |
| WiFi SSID / 密码 | 设备 NVS（刷机不覆盖） | 你自己在配置页扫自己的路由器 |
| 和风天气 API Key / Host | 设备 NVS（默认空） | 你自己去 dev.qweather.com 免费申请 |
| 极速数据（黄历）appkey | 设备 NVS（默认空） | 可选，不填走离线万年历 |
| 城市 / 经纬度 | 设备 NVS（默认空） | 你填自己的城市，经纬度自动解析 |
| 小智账号 | 不在固件里 | 开机屏幕显示 6 位**激活码**，去 xiaozhi.me 绑你自己的账号 |

> 没填 Key 时屏幕上天气 / AQI 显示 `--`、城市显示「未设置城市」，农历宜忌照样离线可用。
> 同理，**作者自己的设备配置也不会被带到你的板子上**——刷同一个 bin，各用各的账号。

---

## 六、数据是怎么来的（每一项都写清楚）

### 1. 天气 / 空气（和风天气，免费）

固件用的是和风天气 **Web API**，两套请求：

| 用途 | 接口 |
| --- | --- |
| 实时天气（温度、天况、湿度） | `/weather/v1/current?location={经度,纬度}` |
| 实时空气质量（AQI、等级） | `/airquality/v1/current?location={经度,纬度}` |
| 城市名 → 经纬度 | 和风 GeoAPI `/geo/v2/city/lookup?location={城市名}` |

**怎么拿到 Key 和 Host（3 分钟）：**

1. 打开 https://console.qweather.com ，注册 / 登录（个人免费版够用）
2. 「项目管理」→「创建项目」→ 类型选 **Web API**
3. 项目里能看到 **API KEY**（一串 32 位字符）
4. 「设置」→ 看你的 **API Host**，形如 `abcxyz.re.qweatherapi.com`（每个人都不一样）
   > 现在和风给每个账号分配独立 Host，**必须填自己的**，不要用公共 `devapi.qweather.com`
5. 把 **Key** 和 **Host** 填进配置页对应输入框，城市填中文城市名

**免费额度**：个人订阅每天 1000 次调用，本固件每 10 分钟拉一次天气 + 空气，一天约 288 次，完全够。

经纬度不用你算：配置页只填城市名，设备启动时调 GeoAPI 拿经纬度并写进 NVS（`weather` 命名空间），之后直接用。

> 天况文案是接口原文，例如接口给「晴间多云」，屏上就显示「晴间多云」，不会自己改成「晴转多云」（改文案需要日预报，这套免费 Key 取不到日预报接口）。

### 2. 万年历 / 农历 / 节假日 / 宜忌

- 农历、干支、生肖、节气、传统节日：内置 `almanac_table.h` 查表（1900–2100），不联网
- 法定节假日与放假区间：内置表（含调休），按国家法定天数算
- 宜 / 忌：内置离线表，不够显示时自动滚动
- **在线增强（可选）**：填了「极速数据」黄历 appkey 就改问在线接口（`https://api.jisuapi.com/huangli/date`，1900–2100 年、免费 100 次/天，一天只查一次并缓存到当天）；不填就完全走离线算法
  > 聚合数据的老黄历数据只做到 2025 年，查 2026 及以后必然返回 `217701 无数据`，所以本固件**不再支持聚合**，只剩极速数据一家。

### 3. 免费点歌（酷狗 / 酷我 / 网易云公开接口，不要 Key）

| 步骤 | 接口 |
| --- | --- |
| 搜歌 | 酷狗 `mobilecdn.kugou.com/api/v3/search/song`、酷我 `search.kuwo.cn/r.s`、网易云 `music.163.com/api/search/get/web` |
| 取播放地址 | 酷狗 `m.kugou.com/app/i/getSongInfo.php?cmd=playInfo&hash=`、酷我 `antiserver.kuwo.cn/anti.s`、网易云 `music.163.com/song/media/outer/url?id=` |
| 取歌词 | 酷狗 `krcs.kugou.com/search` → `lyrics.kugou.com/download` |

**歌词防串歌（v1.0.6 重点修复）**：以前直接取酷狗候选列表第一条，于是《数鸭子》会显示《孤勇者》的歌词。现在改成逐条打分再决定用不用：

- 歌名完全相同 +100，名字对不上直接跳过
- 歌手对得上 +50，对不上 -30
- 时长差 ≤6 秒 +30，差 25 秒以上 -80（防止同名翻唱/片段）
- 总分低于 70 → 这首**不显示歌词**（宁可「暂无歌词」也不张冠李戴）
- LRC 里的「歌名 - 歌手」标题行自动丢掉
- 换歌瞬间先清空上一首歌词，前奏期间显示省略号

> 咪咕源已失效（接口返回 `PE参数格式错误`），已从兜底链摘掉，起歌更快；QQ 音乐免登录拿不到播放直链，只用来核对原唱元数据。汽水 / 洛雪 / 千千 / 豆瓣 / 九天 / 9ku / HiFiNi / 5sing 等实测没有可用直链，不再接。

- 解码：`esp_audio_simple_dec` 解 MP3 → 24 kHz 重采样 → ES8311 输出
- 音柱：音频侧做 12 段 Goertzel 实时能量分析，屏幕按控件真实像素几何铺满，两块板自适应

### 4. 时间

SNTP 自动对时（`ntp.aliyun.com` / `cn.pool.ntp.org`），时区固定东八区。

---

## 七、语音怎么用

### 唤醒
直接说 **「你好小智」**（或你自定义的唤醒词），屏幕出现「我在，请说」，然后说话即可，**不用碰屏幕**。

### 播放中也能控（本地离线口令）

放歌时不用叫唤醒词，直接说，命中会「叮」一声 + 屏幕回执：

| 说 | 效果 |
| --- | --- |
| 停止播放 / 停止 / 别放了 | 停止播放，回待机页 |
| 下一首 / 切歌 | 切到歌单下一首 |
| 大点声 / 小点声 | 音量 ±10 |

### 点歌规则

| 你说 | 行为 |
| --- | --- |
| 播放薛之谦的歌 | 建歌单循环放，`下一首` 依次切 |
| 播放晴天 | 只放这一首，放完回待机 |
| 播放歌曲 / 随便来点 | 随机推荐歌单 |
| 来点儿歌 | 儿歌电台歌单 |
| 音量调到 50 | 音乐音量设成 50% |

---

## 八、固件自动更新（OTA）

### 工作方式

1. 开机联网后请求 `version.json`（2.8 寸）/ `version40.json`（4.0 寸）
2. 比较版本号，比当前新 → 屏幕弹窗「发现新固件 vX → vY，立即更新 / 稍后再说」
3. 点「立即更新」→ 下载新的 app.bin 写入 **另一个 app 分区**（A/B 双分区），完成后自动重启
4. 断线不白下：每轮用 HTTP `Range: bytes=N-` 从已写入的字节续传（最多 8 段），CDN 掐断长连接也能接着下
5. 下载失败不会影响正在运行的旧固件（分区表里 `ota_0` / `ota_1` 各 4MB）

### version.json 格式

```json
{
  "version": "1.1.2",
  "url": "https://aka.doubaocdn.com/s/xxxx",
  "notes": "这次改了什么"
}
```

- 2.8 寸默认：`https://cdn.jsdelivr.net/gh/ba4qao/xiaozhi-esp32s3-lcdwiki@main/fw/version.json`
- 4.0 寸默认：`https://cdn.jsdelivr.net/gh/ba4qao/xiaozhi-esp32s3-lcdwiki@main/fw/version40.json`
- 用 jsdelivr 而不是 `raw.githubusercontent.com`：国内很多网络直连 raw 会被拒，jsdelivr 通；代价是约 12 小时缓存
- 配置页「固件更新 → 固件检查地址」可以改成你自己的地址

### 发新版本怎么做（三步）

1. 改 `main/boards/lcdwiki-es3c28p/fw_update.h` 里的 `FW_VERSION`
2. 编译出 `build/xiaozhi.bin`（2.8）/ `build40/xiaozhi.bin`（4.0），上传拿到 CDN 直链
3. 改 `fw/version.json` / `fw/version40.json` 的 `version`、`url`、`notes`；同时换 `docs/manifest.json` / `docs/manifest40.json` 里的 app 路径

---

## 九、编译（想自己改代码）

```bash
# ESP-IDF v6.1（xtensa-esp-elf 15.2）
cd esp32s3-xiaozhi-fw

# 2.8 寸
idf.py -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.esp32s3;sdkconfig.board" build

# 4.0 寸（换板型 + 独立 build 目录，别把 2.8 的产物覆盖掉）
idf.py -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.esp32s3;sdkconfig.board.es3c40p" \
       -DSDKCONFIG=sdkconfig.es3c40p -B build40 set-target esp32s3
idf.py -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.esp32s3;sdkconfig.board.es3c40p" \
       -DSDKCONFIG=sdkconfig.es3c40p -B build40 build
```

- 板型在 `main/Kconfig.projbuild` 里选（`BOARD_TYPE_LCDWIKI_ES3C28P` / `BOARD_TYPE_BA4QAO_ES3C40P`），`main/CMakeLists.txt` 用它选板级目录
- 分区表：`partitions/v2/16m.csv`（app 各 4MB，assets 8MB）
- 资源包（中文语音提示 + 唤醒模型）在 `0x800000`，改语言 / 换唤醒词后需要重打 `assets.bin`
- 中文字库用 **黑体加粗**（`Dengb.ttf` → `font_cjk16.inc`），不要换细体，小屏上细体糊；字库里已补全中文/全角标点

---

## 十、目录结构（本仓库）

```
.
├─ README.md                     本文件
├─ CHANGELOG.md                  全部更新记录
├─ docs/
│  ├─ index.html                网页刷机页（GitHub Pages 发布目录，带型号选择）
│  ├─ manifest.json             2.8 寸刷机清单（分区 + 固件地址）
│  └─ manifest40.json           4.0 寸刷机清单
└─ fw/
   ├─ version.json              2.8 寸 OTA 清单
   └─ version40.json            4.0 寸 OTA 清单
```

**板级源码包**（含中文字库、农历表）：

- 2.8 寸：`main/boards/lcdwiki-es3c28p/` — <https://aka.doubaocdn.com/s/HnDVHwFuvX>
- 4.0 寸：`main/boards/ba4qao-es3c40p/`（外壳）+ `main/boards/lcdwiki-es3c28p/`（实体，4.0 用 `#include` 复用）— <https://aka.doubaocdn.com/s/ZgPRwLdaH7>

```
lcdwiki-es3c28p/
├─ lcdwiki-es3c28p.cc/.h  板级初始化、配置页、音乐播放器（三源 + 歌词打分）、看门狗
├─ status_page.cc/.h      待机页 / 播放页 / 对话浮层 / 更新弹窗（含 240×320 → 实际分辨率的缩放层）
├─ weather_service.cc/.h  和风天气 + AQI + 极速数据黄历
├─ almanac_local.h        农历 / 节假日 / 宜忌（离线）
├─ almanac_table.h        1900–2100 农历查表
├─ fw_update.cc/.h        OTA 检查与升级（自写续传）
├─ font_cjk16.inc         黑体加粗中文字库（含中文标点）
├─ font_num76/50/72/36/30.inc 数字字库
└─ config.h / config.json 引脚与屏幕参数

ba4qao-es3c40p/           4.0 寸外壳：只放 config.h（4.0 引脚 + 320×480 + ST7796）并 include 上面那份实现
```

---

## 十一、常见问题

**Q：网页刷机页说「浏览器不支持」？**
A：必须 Chrome / Edge 桌面版 89+，Firefox / Safari 不支持 Web Serial。

**Q：刷机页上选错了板子会怎样？**
A：两块板的分区表和资源包完全一样，只有 app 不同；选错就是界面尺寸不对（240×320 的固件刷到 320×480 上会空一块 / 只画左上角），重新选对再刷一次即可。

**Q：点「立即更新」后弹窗没了，也没更新？**
A：这是 v1.1.1 及以前的老问题（TLS 握手把 10KB 栈踩穿 + CDN 掐断长连接后整包作废），v1.1.2 已修：栈提到 16KB、改成 Range 断点续传、失败自动重试。升级到 1.1.2 后不会再出现。

**Q：万年历接口报 `217701 无数据`？**
A：那是聚合数据的老黄历，数据只做到 2025 年。v1.1.2 已把聚合整个移除，只用极速数据（1900–2100）。

**Q：连不上 WiFi，屏幕一直显示配置模式？**
A：长按 BOOT 键进配网，或手机连设备热点（192.168.4.1）配网；配好重启。

**Q：AQI 显示 `--`？**
A：和风 Key 没填 / 额度用完 / Host 填错（要用自己账号的专属 Host，不是 devapi）。

**Q：放歌没声音 / 卡在「正在搜索」？**
A：那首歌免费源没有，固件会自动降级到翻唱或推荐歌单；一直卡住说明网络到音乐接口不通。

**Q：为什么有些歌显示「暂无歌词」？**
A：宁可没歌词也不串歌。歌词只认「同名 + 同歌手 + 时长接近」的候选，打分不够就不显示。

**Q：分和秒为什么挨这么近？**
A：240 px 宽的屏放 3 组数字必须精打细算：时↔分留大间隔、分↔秒贴紧，秒字号小一号、底边对齐；三组都是内容自适应宽度 + 链式排版。

---

## 在线刷机 / 固件下载

- 网页一键刷机（**固定入口**）：<https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/>
- 2.8 寸刷机清单：<https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/manifest.json>
- 4.0 寸刷机清单：<https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/manifest40.json>
- 固件直链（2.8 寸 app，0x20000）：<https://aka.doubaocdn.com/s/mLhYFHVBDG>
- 固件直链（4.0 寸 app，0x20000）：<https://aka.doubaocdn.com/s/yH4C2VYVl1>
- OTA 版本清单：<https://cdn.jsdelivr.net/gh/ba4qao/xiaozhi-esp32s3-lcdwiki@main/fw/version.json>

## 致谢

- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)（MIT）——语音框架、MCP、LVGL 显示层
- [LCDWiki](http://www.lcdwiki.com/)——屏幕与板级资料
- 和风天气、极速数据、酷狗 / 酷我 / 网易云音乐公开接口
- 界面版式参考「小鹿 / 鹿戴马」固件

## 许可

代码部分沿用 xiaozhi-esp32 的 MIT 许可；界面与板级改动（BA4QAO 自研部分）同样 MIT。
**固件按现状提供，刷机有风险，自担。**
