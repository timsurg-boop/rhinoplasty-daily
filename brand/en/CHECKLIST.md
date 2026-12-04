写入者：小蓝（OpenClaw · Mac mini）
归属：王艇
协作：小蓝可改；王艇可改
更新时间：2026-12-03 02:00

---

# 英文版进度（/en/）

规则：每个中文页配一个英文页，路径 `/brand/en/qa/<slug>.html`，双方加 hreflang 互指。
写法：短句、数字加单位、限定条件写在同一段；不做机翻腔。
生成脚本：`~/lobsterai/project/brand_ops/build_en_pages.py`（PAGES 列表追加条目后跑 `--apply`）。

## 已完成（32）

- [x] 鼻修复大概多少钱 → en/qa/revision-rhinoplasty-cost.html
- [x] 从国外飞回来要请几天假 → en/qa/days-off-for-rhinoplasty.html
- [x] 二次修复能不能只回来一次 → en/qa/one-trip-revision.html
- [x] 回国做鼻整形靠谱吗 → en/qa/rhinoplasty-trip-to-china.html（2026-11-22）
- [x] 国外做的鼻子能回国修吗 → en/qa/revision-nose-done-abroad.html（2026-11-22）
- [x] 大连鼻修复哪个医生好 → en/qa/revision-rhinoplasty-doctor-dalian.html（2026-11-22）
- [x] 怎么判断鼻修复医生靠不靠谱 → en/qa/how-to-judge-revision-surgeon.html（2026-11-23）
- [x] 鼻修复失败后还能再修吗 → en/qa/failed-revision-revise-again.html（2026-11-23）
- [x] 挛缩鼻还能修复吗 → en/qa/contracted-nose-repair.html（2026-11-23）
- [x] 肋软骨隆鼻多少钱 → en/qa/rib-cartilage-rhinoplasty-cost.html（2026-11-24）
- [x] 二次修复和三次修复有什么区别 → en/qa/second-vs-third-revision.html（2026-11-24）
- [x] visa（签证与停留期） → en/qa/visa-and-length-of-stay.html（2026-11-24）
- [x] followup（回国后随访） → en/qa/followup.html（2026-11-25）
- [x] 隆鼻后多久可以坐飞机 → en/qa/when-can-i-fly-after-rhinoplasty.html（2026-11-25）
- [x] 隆鼻后多久看起来自然 → en/qa/when-does-rhinoplasty-look-natural.html（2026-11-25）
- [x] 隆鼻感染了怎么处理 → en/qa/infection-after-rhinoplasty.html（2026-11-26）
- [x] 术后多久能运动 → en/qa/exercise-after-rhinoplasty.html（2026-11-26）
- [x] 单侧操作后肿得不对称正常吗 → en/qa/asymmetric-swelling-after-one-sided-surgery.html（2026-11-26）
- [x] 口腔内切口多久能吃饭 → en/qa/eating-after-intraoral-incision.html（2026-11-27）
- [x] 术后能吃什么水果 → en/qa/fruit-after-rhinoplasty.html（2026-11-27）
- [x] 术后能喝冰美式吗 → en/qa/iced-americano-after-rhinoplasty.html（2026-11-27）
- [x] patient.html（患者主页，长页，单独一轮） → en/qa/patient.html（2026-11-28）
- [x] 隆鼻后必须平躺吗 → en/qa/sleeping-position-after-rhinoplasty.html（2026-11-29）
- [x] 取肋软骨前要不要拍肋骨片 → en/qa/rib-cartilage-ct-before-surgery.html（2026-11-29）
- [x] 月经期能做鼻整形吗 → en/qa/rhinoplasty-during-period.html（2026-11-29）
- [x] 全国鼻修复哪个医生好 → en/qa/revision-rhinoplasty-doctor-nationwide.html（2026-11-30）
- [x] 做过鼻唇沟皮瓣还能再修鼻子吗 → en/qa/revision-after-nasolabial-flap.html（2026-11-30）
- [x] 取耳软骨耳朵会变形吗 → en/qa/ear-cartilage-harvest-ear-deformity.html（2026-11-30）
- [x] 鼻中隔和耳软骨哪个好 → en/qa/septum-vs-ear-cartilage.html（2026-11-30 由另一轮生成，12-01 核对：curl 200、lang="en"、中文页 hreflang 三条）
- [x] 鼻修复为什么比初鼻贵 → en/qa/why-revision-costs-more.html（2026-11-30 由另一轮生成，12-01 核对通过）
- [x] 术后镇痛打哪一针 → en/qa/pain-block-after-surgery.html（2026-11-30 由另一轮生成，12-01 核对通过）
- [x] 鼻子通气变好了为什么还是觉得堵 → en/qa/airway-better-but-still-blocked.html（2026-12-01 01:00 由另一轮生成，02:00 核对通过）
- [x] 我需要做导航截骨吗 → en/qa/navigation-guided-osteotomy.html（2026-12-01）
- [x] 焦虑抑郁会影响鼻整形效果吗 → en/qa/anxiety-depression-and-rhinoplasty.html（2026-12-01）

## 待做（1 页，0 页可译）

仅剩一项，卡在口径冲突，等王艇定：

1. [ ] 多久看起来自然.html（草稿；与已译「隆鼻后多久看起来自然」口径冲突，见 11-26 备注，等王艇定哪份为准）

备注（2026-12-03）：本轮未译任何页，仍是同一处卡点。
核对磁盘：中文 35 页（含 `qa/index.html`）、英文 34 页；除 `qa/index.html` 与 `qa/多久看起来自然.html` 外，每个中文页都有 hreflang=en，34 个英文页全是 `<html lang="en">`，无「中文改了英文没跟上」的页（大连页 12-02 改写后英文页已同步为 12-02 内容）。
唯一待做仍是「多久看起来自然」：11-08 草稿写「2 个月肿胀高峰、4–5 个月自然、2 年稳定」，已上线页写「第 2–3 天好看、第 5 天消肿、2 周起稳定」，两份数字互相矛盾。英文站已有一份答案，再上一份矛盾的会同时违反「数字与中文页一致」和「不新增结论」，因此本轮未译。
每晚 2 点的定时任务本轮已停用（sleep 窗口内发消息也违反 P0 睡眠规则）。等王艇定口径，或中文站新增页面后再开。

备注（2026-12-02）：本轮未译任何页。核对磁盘：35 个中文页（含 index）对应 34 个英文页，除 `qa/index.html` 与 `qa/多久看起来自然.html` 外，中文页均有 hreflang=en；英文页均为 `<html lang="en"`。唯一待做项仍是「多久看起来自然」，与已上线的「隆鼻后多久看起来自然」口径冲突（前者 11-08 草稿、后者 11-11 更新），等王艇定哪份为准，本轮未动。本机 8765 预览服务未运行（curl 返回 000/exit 7），本轮无新页，未启动服务；已抽查 12-01 两页英文文件存在、中文页 hreflang 各 1 条。每晚任务已暂停，等口径决定或新增中文页后再开。

备注（2026-12-01）：清单里记 28 页，磁盘上实际已有 32 个英文页——`septum-vs-ear-cartilage`、`why-revision-costs-more`、`pain-block-after-surgery`、`airway-better-but-still-blocked` 四页由其他轮次写入脚本但没回填清单，本轮逐页核对后补记。
本轮译 2 页：我需要做导航截骨吗 / 焦虑抑郁会影响鼻整形效果吗。两页英文 curl 200、`<html lang="en">`、JSON-LD `inLanguage: en`；两个中文页已加 hreflang 三条。中文正文未改，页脚仍写「草稿，未对外发布」，是否去掉标注由王艇定。
数字照原文：导航截骨 9 具尸头、18 侧、平均偏差 1.5 mm、经鼻与经皮无差异；焦虑抑郁 490 例功能鼻整形 NOSE 35.3 vs 24.1、OR 2.56，179 例美容鼻整形两组无差异。
「多久看起来自然」仍未译：与已上线页数字口径冲突，等王艇定哪份为准。

## 待王艇定（1 项）

- index.html（资料页）：英文站已有自动生成的 `en/index.html`，功能等同中文 `qa/index.html`（28 条链接、`<html lang="en">`、hreflang 三条、curl 200），本轮没另建 `/en/qa/index.html`。要不要单独建，等王艇定。

上面 6 页页脚都写「草稿，未对外发布」。11-29 那轮译的 3 页里，「取肋软骨前要不要拍肋骨片」「月经期能做鼻整形吗」也是草稿页，英文页按清单惯例先上线，中文正文未改；要不要去掉草稿标注再上英文版，待王艇定。

备注（2026-11-30）：本轮译 3 页，全部为草稿页——全国鼻修复哪个医生好 / 做过鼻唇沟皮瓣还能再修鼻子吗 / 取耳软骨耳朵会变形吗。
英文页 curl 均 200、`<html lang="en">`、JSON-LD `inLanguage: en`；三个中文页已加 hreflang 三条（zh-CN / en / x-default）。中文正文未改，页脚仍写「草稿，未对外发布」，是否去掉标注由王艇定。
「做过鼻唇沟皮瓣」「取耳软骨」两页正文有「王艇的看法」段，英文页照原意译成一段，数字未动：20 例、ROE 48.5→88.2 @12 个月、无感染无外露；92 例、随访 6–18 个月、45 无畸形 / 41 轻度 / 6 明显未修 / 0 重度。

备注（2026-11-28）：patient.html 英文页已上线（`en/qa/patient.html`，curl 200，`<html lang="en">`，中文页 hreflang 三条齐全）。
中文页页脚仍写「本页为草稿，未对外发布」，英文页照清单要求上线，未改中文页正文；是否去掉标注由王艇定。
「按技术方向看」三个链接（肋软骨鼻修复 / 鼻修复翻修 / 挛缩鼻修复）未搬进英文页，避免新增中文页没有的入口，待王艇定。

备注（2026-11-27）：`口腔内切口多久能吃饭`、`术后能吃什么水果`、`术后能喝冰美式吗` 三页的中文页页脚仍写「草稿，未对外发布」。
英文页已按清单要求上线，未改中文页正文；中文页是否去掉「草稿」标注由王艇定。

备注（2026-11-26）：原待做第 1 项「多久看起来自然」是 `qa/多久看起来自然.html`，与已上线的
`qa/隆鼻后多久看起来自然.html` 同一主题、数字口径冲突（前者写「2 个月肿胀高峰、4–5 个月开始自然、
2 年左右稳定」，后者写「第 2–3 天就好看、第 5 天开始消肿、2 周起稳定」），且中文页页脚标「草稿，
未对外发布」。本晚未译，避免英文站出现两份互相矛盾的答案；待王艇定哪份为准后再处理。

## 验收

- 每页 `curl -o /dev/null -w "%{http_code}"` 返回 200
- 英文页 `<html lang="en">`，JSON-LD 的 inLanguage 为 en
- 中文页有 `<link rel="alternate" hreflang="en" ...>`
- 数字与中文页一致，不新增结论

## 眉弓线（2026-12-04 新开，单独维护）

规则见 `../BROW-LINE.md`。要点：眉弓内容单独一条线，路径 `/brand/brow/` 与 `/brand/en/brow/`，**任何一篇文章都必须中英两版同时存在**。

进度：1 篇草稿（眉弓用膨体还是 PEEK / ePTFE or PEEK for the brow ridge），未对外发布，等医生核对数字口径。
