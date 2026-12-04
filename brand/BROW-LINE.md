# 眉弓线（独立栏目）· 规则与进度

写入者：小蓝（OpenClaw · Mac mini）
归属：王艇
协作：小蓝可改；王艇可改
更新时间：2026-12-04 12:20

---

## 一、为什么单开一条线

王艇 2026-12-04 定：**眉弓内容会越来越多，另开一条线。** 不挂在鼻修复问答目录下，避免两条线的检索意图互相稀释。

## 二、路径

| 项 | 中文 | 英文 |
|---|---|---|
| 栏目首页 | `/brand/brow/index.html` | `/brand/en/brow/index.html` |
| 单篇 | `/brand/brow/<中文标题>.html` | `/brand/en/brow/<english-slug>.html` |

磁盘位置：`rhinoplasty_report/site/brand/brow/`、`rhinoplasty_report/site/brand/en/brow/`

## 三、硬规则

1. **任何一篇文章都必须有英文版，中文页和英文页同时存在、同时更新。** 只有中文没有英文 = 没写完，不许发。
2. 每对页面互相加三条 `hreflang`（zh-CN / en / x-default），`x-default` 指英文页。
3. 英文是重写，不是机翻；一处数字改了，两边同一天改。
4. 配色、字号、版式照抄现有 `/brand/qa/` 模板，不另起风格。
5. 数字（毫米、天数、价格）如果只有口述来源，写「本院常用」并标待核，不写成行业标准。
6. `sitemap.xml` 由 `build_site.py` 扫盘生成（`render_sitemap_extra`），新页面放到 `brand/brow/` 下会自动进 sitemap，不用改代码。
7. 页面 footer 在医生核对前写「草稿，未对外发布」；核对后写「已核口径，待上线」；推上线后只留更新日期。**发布前确认文件权限 644**——用 write 工具新写的文件默认 600，rsync -a 会把它原样带上去，nginx 读不了就是 403。
8. 高度口径（2026-12-04 王艇定）：**常规 4 毫米，条件精细的 1.25 毫米**；膨体「5 毫米以上料少」保留。全站眉弓内容一律用这两个数。

## 四、术语表（眉弓线专用，写稿一律照此）

| 中文 | 英文 | 备注 |
|---|---|---|
| 眉弓 | brow ridge | 不用 brow bone |
| 膨体 | ePTFE | 不写 Gore-Tex |
| PEEK | PEEK | 全称 polyetheretherketone，首次出现给全称 |
| 钛钉 | titanium screw | |
| 眉间／印堂 | glabella | 面相叫「命宫」，对外不写命宫 |
| 皱眉肌 | corrugator | 转写里被听成「捏肌」，待音频核对 |
| 上睑 | upper eyelid | 转写里被听成「上睛」 |
| 压缩率 | compression rate | |
| 包膜 | capsule | |
| 骨膜 | periosteum | |
| 台阶感 | step-off | |
| 发际线切口 | hairline incision | |
| 剥离 | dissection | 转写里被听成「玻璃」 |

## 五、进度

| # | 选题 | 中文页 | 英文页 | 状态 |
|---|---|---|---|---|
| 1 | 眉弓用膨体还是 PEEK | `brow/眉弓材料怎么选.html` | `en/brow/brow-implant-material.html` | 2026-12-04 已上线（4 毫米／1.25 毫米） |
| 2 | 眉弓做到多少毫米合适 | — | — | 待写 |
| 3 | 什么人适合做高眉弓 | — | — | 待写 |
| 4 | 眉弓切口藏在哪 | — | — | 待写 |
| 5 | PEEK 眉弓与 CT、安检 | — | — | 待写（素材已在采访 14:37–15:20） |

## 六、素材出处

`ip_pilot/audio_src/眉弓知识采访-连胜街156号-2.m4a`（18:41）
转写：`ip_pilot/transcripts/眉弓知识采访-连胜街156号-2.txt`（原始，含错字）
校正：`ip_pilot/transcripts/眉弓知识采访-连胜街156号-2.校正.md`（术语已改，6 个词待音频核对）
可用片段评估：`ip_pilot/notes/2026-12-04-眉弓采访-海外站可用片段.md`
