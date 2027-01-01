# 小智 · ESP32-S3 2.8 寸屏自研固件（BA4QAO）

> 基于 [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) v2.7.0 二次开发，专为 **LCDWiki ES3C28P / NRL 伴侣同构板（240×320 ILI9341V + ES8311 + 16MB Flash + 8MB PSRAM）** 定制。
> 做了三件原厂固件没做的事：**能看天气万年历的待机页**、**能免费点歌还能放歌时语音切歌**、**网页配置 + 开机自动查更新**。

- **[点这里网页一键刷机](https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/)**（GitHub Pages 固定入口，地址不再变；Chrome / Edge 桌面版，需串口）
- 开机自动检查新固件 → 屏幕弹窗「立即更新 / 稍后再说」，下载进度就在弹窗里显示  
- 配置页内置「固件更新」模块，也能手动检查、手动升级  

<img src="https://aka.doubaocdn.com/s/4qkIOGXdVF" width="240" alt="待机页">

---

## 一、功能清单

| 分类 | 功能 |
| --- | --- |
| 待机页 | 时分秒（窄体大数字：时分 76px / 秒 50px，时白分橙秒红，时/分大间隔、分/秒紧贴底边）、年月日 + 星期、农历（含干支/生肖）、节假日倒计时 + 放假区间、宜 / 忌（滚动显示）、城市 + 空气指数圆章 + AQI 等级、天气图形、温度/湿度竖条贴屏幕最下沿（湿度一组靠右）、顶栏 WiFi / IP 胶囊 / 电池图标+百分比整体靠右、节假日胶囊粉色+白字 |
| 语音 | 唤醒词「你好小智」直接对话，**不用点屏幕**；唤醒词可改成任意拼音 |
| 音乐 | 对讲机式点歌：说「播放薛之谦的歌」放整个歌手歌单，说「播放歌曲」随机推荐；支持歌词、彩色音柱、`下一首` / `停止播放` / `大点声` **本地离线口令**（不联网也能识别） |
| 对话 | 唤醒后对话框显示「我说的话 / 小智的回复」聊天记录 |
| 配置 | 网页后台（直接输设备 IP，80 端口）；WiFi 扫描选网、城市只填城市名自动算经纬度、唤醒词、电池分压比、点歌、**固件更新** |
| 更新 | 开机自动查 `version.json`，有新版弹窗，**弹窗里直接显示下载进度条**（不跳页面）；配置页可手动检查 / 升级；OTA 写入另一个 app 分区，失败不影响旧版本 |

---

## 二、界面预览

| 待机页（天气 + 万年历） | 音乐播放页 |
| --- | --- |
| <img src="https://aka.doubaocdn.com/s/4qkIOGXdVF" width="240"> | <img src="https://aka.doubaocdn.com/s/QhqBNl5Y0i" width="240"> |

| 开机发现新固件（立即更新 / 稍后再说） | 网页配置页 |
| --- | --- |
| <img src="https://aka.doubaocdn.com/s/5ESJOgCbt0" width="240"> | <img src="https://aka.doubaocdn.com/s/IByU7U1go4" width="240"> |

| 弹窗内直接显示下载进度（不跳转别的页面） | 待机页顶栏 / 底部细节 |
| --- | --- |
| <img src="https://aka.doubaocdn.com/s/KPdkvuwlsh" width="240"> | 电池图标 + 百分比整体靠右、湿度图标 + 百分比贴右边、节假日胶囊粉色 + 白字 |

> 截图由固件自带的 `/shot` 接口从屏幕上直接抓取（240×320 → 放大 2 倍），不是 P 图。

---

## 三、刷机（三种方式，选一种）

### 方式 1：网页一键刷（推荐，全新板子也能刷）

**刷机页地址（固定入口，永久有效）：<https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/>**

> 由 GitHub Pages 托管 `main` 分支的 `/docs` 目录，**地址以后不会变**；每次发版只更新 `docs/manifest.json` 里的 app 路径与版本号。
> 备用 CDN 镜像（每次发版地址会重新生成）：<https://aka.doubaocdn.com/s/FEKS2DJgJZ>

1. 电脑用 **Chrome / Edge** 打开上面的刷机页
2. 用 **USB-C 数据线**把板子插到电脑（不是充电线）
3. 点「Connect」，选 `USB 串行设备 (COMx)`，点「安装」
4. 等进度到 100%，板子自动重启

> 页面用的是 [ESP Web Tools](https://esphome.github.io/esp-web-tools/)，会按分区写入 bootloader / 分区表 / app / 资源包，**不需要装 ESP-IDF**。

### 方式 2：命令行（已经装了 ESP-IDF 的人）

```bash
esptool.py --chip esp32s3 -p COM6 -b 921600 write_flash \
  0x0      bootloader.bin \
  0x8000   partition-table.bin \
  0xd000   otadata.bin \
  0x20000  xiaozhi-app.bin \
  0x800000 assets.bin
```

### 方式 3：已经跑了老版本 → 直接 OTA

配置页 →「固件更新」→「检查更新」→ 有新版就点「立即更新」；或者等下次开机自动弹窗。

---

## 四、第一次上手

1. 刷完开机，屏幕顶栏会显示 **设备 IP**（例如 `192.168.31.12`）
2. 手机 / 电脑连同一个 WiFi，浏览器直接输入这个 IP（**不用加端口**）→ 打开配置页
3. 依次填：
   - **WiFi**：点「扫描附近」选自己的路由器，填密码
   - **天气**：填城市名（例如 `扬州`），经纬度留空 → 设备自己调 GeoAPI 解析
   - **和风天气 Key**：见下一节
   - **唤醒词**（可选）：拼音，空格分隔，例如 `ni hao xiao zhi`
4. 点「保存并重启设备」

> 也可以直接对设备说「把城市改成南京」「把唤醒词改成你好小豆」，设备会自己改配置并回答你。

---

## 五、数据是怎么来的（每一项都写清楚）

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
4. 「设置」→ 看你的 **API Host**，形如 `mm4ewwm22d.re.qweatherapi.com`
   > 现在和风给每个账号分配独立 Host，**必须填自己的**，不要用公共 `devapi.qweather.com`
5. 把 **Key** 和 **Host** 填进配置页对应输入框，城市填中文城市名

**免费额度**：个人订阅每天 1000 次调用，本固件每 10 分钟拉一次天气 + 空气，一天约 288 次，完全够。

经纬度不用你算：配置页只填城市名，设备启动时调 GeoAPI 拿经纬度并写进 NVS（`weather` 命名空间），之后直接用。

### 2. 万年历 / 农历 / 节假日 / 宜忌（完全离线）

- 农历、干支、生肖、节气、传统节日：内置 `almanac_table.h` 查表（1900–2100），不联网
- 法定节假日与放假区间：内置表（含调休），按国家法定天数算，例如元旦 1 天也按 3 天放假区间显示
- 宜 / 忌：内置离线表，不够显示时自动滚动
- 原来用聚合数据万年历接口，额度耗尽后已全部离线化，**不需要任何 Key**

### 3. 免费点歌（酷狗公开接口，不要 Key）

| 步骤 | 接口 |
| --- | --- |
| 搜歌 | `http://mobilecdn.kugou.com/api/v3/search/song?format=json&keyword=关键词&page=1&pagesize=15` |
| 取播放地址 | `http://m.kugou.com/app/i/getSongInfo.php?cmd=playInfo&hash={hash}` |
| 取歌词 | `http://krcs.kugou.com/search?ver=1&man=yes&client=mobi&keyword=&duration=&hash={hash}` → `http://lyrics.kugou.com/download?ver=1&client=pc&id=..&accesskey=..&fmt=lrc&charset=utf8` |

- 解码：`esp_audio_simple_dec` 解 MP3 → 24 kHz 重采样 → ES8311 输出
- 版权原因，酷狗上一部分原唱不提供免费直链（返回 VIP），固件做了**三级退源**：
  1. 先找原唱
  2. 原唱无源 → 同名翻唱 / Live 版
  3. 还是没有 → 随机推荐歌单（热门歌曲 / 华语流行 / 经典老歌 / 抖音热歌 / 轻音乐 / 民谣 / 情歌 / 粤语金曲）
- 所以「播放周杰伦」可能会放到翻唱版，这不是 bug，是免费源就这么点东西

### 4. 时间

SNTP 自动对时（`ntp.aliyun.com` / `cn.pool.ntp.org`），时区固定东八区。

---

## 六、语音怎么用

### 唤醒
直接说 **「你好小智」**（或你自定义的唤醒词），屏幕出现「我在，请说」，然后说话即可，**不用碰屏幕**。

### 播放中也能控（本地离线口令）

放歌时不用叫唤醒词，直接说，命中会「叮」一声 + 屏幕回执：

| 说 | 效果 |
| --- | --- |
| 停止播放 / 停止 / 别放了 | 停止播放，回待机页 |
| 下一首 / 切歌 | 切到歌单下一首 |
| 大点声 / 小点声 | 音量 ±10 |

> 这些口令是本地关键词识别（和唤醒词同一套解码器），**不联网、不经过云端 ASR**，所以放歌时也一定能用。

### 点歌规则

| 你说 | 行为 |
| --- | --- |
| 播放薛之谦的歌 | 建 15 首歌单循环放，`下一首` 依次切 |
| 播放晴天 | 只放这一首，放完回待机 |
| 播放歌曲 / 随便来点 | 随机推荐歌单 |
| 音量调到 50 | 音乐音量设成 50% |

---

## 七、固件自动更新（OTA）

### 工作方式

1. 开机联网后请求 `version.json`
2. 比较版本号，比当前新 → 屏幕弹窗「发现新固件 vX → vY，立即更新 / 稍后再说」
3. 点「立即更新」→ 下载新的 app.bin 写入 **另一个 app 分区**（A/B 双分区），完成后自动重启
4. 下载失败不会影响正在运行的旧固件（分区表里 `ota_0` / `ota_1` 各 4MB）

### version.json 格式

```json
{
  "version": "1.0.3",
  "url": "https://aka.doubaocdn.com/s/4qliRVU71c",
  "notes": "修复歌词间距；新增 XX"
}
```

- 默认地址：`https://cdn.jsdelivr.net/gh/ba4qao/xiaozhi-esp32s3-lcdwiki@main/fw/version.json`
  - 用 jsdelivr 而不是 `raw.githubusercontent.com` 的原因：**国内很多网络直连 raw 会被拒**（我这边实测设备 `ESP_ERR_HTTP_CONNECT`），jsdelivr 通
  - 代价：jsdelivr 对 `@main` 有约 **12 小时缓存**，所以发版后设备最多要等半天才看到；急着升级就把配置页的检查地址换成你自己的服务器
- 配置页「固件更新 → 固件检查地址」可以改成你自己的地址（支持 http / https）
- 固件本体放 CDN（`https://aka.doubaocdn.com/s/...`），带 302 跳转也能正常下载（固件里已处理跳转 + 给 version.json 请求加了时间戳参数）

### 发新版本怎么做（三步）

1. 改 `main/boards/lcdwiki-es3c28p/fw_update.h` 里的 `FW_VERSION`（例如 `1.0.2`）
2. 编译出 `build/xiaozhi.bin`，上传到固件托管（本项目用 CDN 直链，上传后拿到 `https://aka.doubaocdn.com/s/xxxx` 这样的地址）
3. 改本仓库 `fw/version.json` 的 `version`、`url`、`notes` 三个字段（`url` 填第 2 步拿到的直链）；同时把新 bin 地址换进 `docs/manifest.json`

设备下次开机（或配置页点「检查更新」）就会提示更新。注意 jsdelivr 的 12 小时缓存。
**网页刷机页地址不用动**——它托管在 GitHub Pages，读的是仓库里的 `docs/manifest.json`。

---

## 八、编译（想自己改代码）

```bash
# ESP-IDF v6.1（xtensa-esp-elf 15.2）
cd esp32s3-xiaozhi-fw
idf.py set-target esp32s3
idf.py build
idf.py -p COM6 flash
```

- 分区表：`partitions/v2/16m.csv`（app 各 4MB，assets 8MB）
- 资源包（中文语音提示 + 唤醒模型）在 `0x800000`，改语言 / 换唤醒词后需要重打 `assets.bin`
- 中文字库用 **黑体加粗**（`Dengb.ttf` → `font_cjk16.inc`），不要换细体，小屏上细体糊

---

## 九、目录结构（本仓库）

```
.
├─ README.md                 本文件
├─ CHANGELOG.md              全部更新记录
├─ docs/
│  ├─ index.html             网页刷机页（GitHub Pages 发布目录）
│  └─ manifest.json          刷机清单（分区 + 固件地址）
└─ fw/
   └─ version.json           OTA 版本清单（设备开机来查这个）
```

**完整板级源码包（含中文字库、农历表）**：<https://aka.doubaocdn.com/s/jziTu7Zj7b>（1.1 MB zip，解压后放进 `main/boards/lcdwiki-es3c28p/`）

```
lcdwiki-es3c28p/
├─ lcdwiki-es3c28p.cc/.h  板级初始化、配置页、音乐播放器、看门狗
├─ status_page.cc/.h      待机页 / 播放页 / 对话浮层 / 更新弹窗
├─ weather_service.cc/.h  和风天气 + AQI
├─ almanac_local.h        农历 / 节假日 / 宜忌（离线）
├─ almanac_table.h        1900–2100 农历查表
├─ fw_update.cc/.h        OTA 检查与升级
├─ font_cjk16.inc         黑体加粗中文字库（lv_font_conv 生成）
├─ font_num76/50/72/36/30.inc 数字字库（76/50 = 当前时分秒）
└─ config.h / config.json 引脚与屏幕参数
```

> 刷机用的 5 个 `.bin` 也不走仓库（GitHub 不适合放 4MB 二进制），统一放在 CDN 直链上，地址写在 `docs/manifest.json` 里；想换托管只要改那个文件。

---

## 十、常见问题

**Q：网页刷机页说「浏览器不支持」？**  
A：必须 Chrome / Edge 桌面版 89+，Firefox / Safari 不支持 Web Serial。

**Q：连不上 WiFi，屏幕一直显示配置模式？**  
A：长按 BOOT 键进配网，或手机连设备热点配网；配好重启。

**Q：AQI 显示 `--`？**  
A：和风 Key 没填 / 额度用完 / Host 填错（要用自己账号的专属 Host，不是 devapi）。

**Q：放歌没声音 / 卡在「正在搜索」？**  
A：酷狗那首歌没有免费源，固件会自动降级到翻唱或推荐歌单；如果一直卡住，说明网络到酷狗不通，换个网络试试。

**Q：分和秒为什么挨这么近？**  
A：240 px 宽的屏放 3 组数字必须精打细算。v1.0.3 起按参考图重排：**时↔分留大间隔（约 50 px）、分↔秒紧贴（16 px）**，秒字号比时分小一号、底边对齐分钟底边；三组都是内容自适应宽度 + 链式排版，位数变多也不会叠字。

**Q：刷机页地址以后还会变吗？**  
A：不会了。刷机页已经挂到 GitHub Pages（仓库 Settings → Pages，源为 `main` 分支 `/docs`），地址固定为 <https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/>，发版只换 `docs/manifest.json` 和 `fw/version.json`。

---

## 在线刷机 / 固件下载

- 网页一键刷机（**固定入口**）：<https://ba4qao.github.io/xiaozhi-esp32s3-lcdwiki/>
- 备用 CDN 镜像（每次发版地址会变）：<https://aka.doubaocdn.com/s/FEKS2DJgJZ>
- 刷机清单（分区表 + 各 bin 直链）：<https://aka.doubaocdn.com/s/Prs3hw3KZv>
- 固件直链（app，0x20000）：<https://aka.doubaocdn.com/s/4qliRVU71c>
- OTA 版本清单：<https://cdn.jsdelivr.net/gh/ba4qao/xiaozhi-esp32s3-lcdwiki@main/fw/version.json>

## 致谢

- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)（MIT）——语音框架、MCP、LVGL 显示层
- [LCDWiki ES3C28P](http://www.lcdwiki.com/)——屏幕与板级资料
- 和风天气、酷狗音乐公开接口
- 界面版式参考「小鹿 / 鹿戴马」固件

## 许可

代码部分沿用 xiaozhi-esp32 的 MIT 许可；界面与板级改动（BA4QAO 自研部分）同样 MIT。  
**固件按现状提供，刷机有风险，自担。**

