# rime-frost-personal

Aries 的白霜拼音三端同步仓库：桌面（小狼毫/AIME）与 iPhone 紫毫共用同一套方案与词库。
紫毫通过「方案 → 远程导入」填本仓库地址即可同步，设每日/每周自动更新跟随 main 分支。

## 内容与版本

- 白霜拼音 1.0.6（gaboolic/rime-frost，GPL-3.0）：`rime_frost`（全拼）、`rime_frost_double_pinyin_flypy`（小鹤双拼）、`rime_frost_t9`（九键）
- 词库：`cn_dicts/`（8105/41448/GB18030-2022/base/ext/others/corrections/tencent）+ `cn_dicts_cell/` 细胞词库 。composite/base/ext/medication/game/food 因推送通道单文件上限拆成多个文件，内容与上游一致；tencent 与桌面一致保持未启用（import 已注释）
- 其他方案文件保留：注音、朙月拼音、各双拼变体、笔画九键等（五笔、仓颉、墨奇小鹤单字已按机主意愿移除）（`default.yaml` 的 schema_list 只启用白霜全拼，小鹤/九键及其余方案文件在仓内备用（取消注释即可启用））
- `essay.txt`、`zh-moqi.gram`、`opencc/`（含 .ocd2）、`custom_phrase.txt`（个人快捷短语）均已包含
- 拆字反查已指向 extended 词典，避免手机重复编译一份 60MB 词库
- 个人补丁（万象语法参数、extended 词典指向、contextual_suggestions 等）已直接写进 `rime_frost.schema.yaml` 本体，不依赖 custom.yaml 是否生效；`rime_frost.custom.yaml` 保留同值补丁作冗余
- 腾讯词向量（tencent_1/2/3）保持未启用：34 万条权重全为 0 的长尾短语，与桌面/Mac 一致；想启用取消 extended 词典里的注释即可
- 英文：`melt_eng` + `en_dicts/en_ext`（含个人英文补充）
- 个人热词：`hotwords.dict.yaml`（C3 版），经 `rime_frost.extended.dict.yaml` 的 import_tables 并入主词典
- 语法参数：各方案的 `*.custom.yaml` 挂万象整句模型（non_collocation_penalty -4、collocation -14 等，与桌面一致）
- 简繁转换：opencc 的 .ocd2 词典已随仓库分发；紫毫 App 层也有输出文字转换，两者可并存

## 语法模型（万象）不在本仓库

万象 LTS 模型约 382MB，超过 GitHub 单文件 100MB 上限，不随仓库分发。
在紫毫「方案 → 语法模型」里下载万象完整版即可；方案已指向 `wanxiang-lts-zh-hans`。
模型未下载时整句组词会暂时没有模型加成，先在紫毫里下好万象再部署。

## 同步说明

- 本仓库同步的是**方案与词库**（静态文件），紫毫自动更新后重新部署生效。
- **打过的词（学习记录 userdb）不走本仓库**：紫毫存 iCloud「紫毫」文件夹，桌面端 installation.yaml 的 sync_dir 指向同一文件夹即可三端合并（需紫毫 Pro 多设备同步 + 允许完全访问）。

## 不包含

- Suzu 神经重排（iOS 键盘扩展无法加载原生推理插件，桌面独有）
- ✦/✧ AI 标志与 commit_log 的 AI 字段（依赖 Suzu；白霜自带的「用户词加 *」标记在 iOS 照常工作）

## 许可

白霜拼音及其词库按 GPL-3.0 发布（见 LICENSE）。hotwords.dict.yaml 为个人词表。
