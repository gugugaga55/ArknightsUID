# ArknightsUID

GsCore 明日方舟插件，支持自有森空岛登录（凭据/扫码），也可回退复用 EndUID 登录凭据。

## 安装

首先参考核心安装：https://docs.sayu-bot.com/

```bash
cd gsuid_core/gsuid_core/plugins
# 国内服务器：CNB 镜像，与 GitHub 同步（issue / PR 仍走 GitHub）
git clone https://cnb.cool/gugugaga55/ArknightsUID.git
# 或 GitHub 源
git clone https://github.com/gugugaga55/ArknightsUID.git
```

**安装与更新都不要走 core 里名字同为「ArknightsUID」的入口。** 插件商店中的 ArknightsUID 与 core 内置镜像源下的 `gscore-mirror/ArknightsUID` 都是另一个同名项目（[baiqwerdvd/ArknightsUID](https://github.com/baiqwerdvd/ArknightsUID)，原版插件），不是本插件：

- `core安装插件 ArknightsUID` 装到的是原版。请用上面的 `git clone`；网页控制台按 git URL 安装也可以，但前提是 core 镜像源保持默认的 GitHub（`core设置镜像 github`）——镜像模式下它只按仓库名取包，取到的仍是原版。
- `core应用镜像` 与网页控制台的镜像切换会把本插件的更新源改到原版仓库（任何模式，包括恢复 GitHub），因为 core 按目录名到插件商店查原始地址。此后 `core更新插件` 会因两边历史无关而失败，网页控制台的「强制更新」更会把插件目录直接替换成原版代码。其他插件需要 core 镜像时，执行后请单独把本插件改回来（见[更新源切换](#更新源切换)）。

### 更新源切换

更新（`core更新插件 ArknightsUID`、每日自动更新）走插件目录自己的 `origin`，从哪个地址克隆，之后就从哪里更新。已从 GitHub 安装的部署可以随时切换：

```bash
# 切到 CNB 镜像
git -C gsuid_core/gsuid_core/plugins/ArknightsUID remote set-url origin https://cnb.cool/gugugaga55/ArknightsUID.git
# 切回 GitHub
git -C gsuid_core/gsuid_core/plugins/ArknightsUID remote set-url origin https://github.com/gugugaga55/ArknightsUID.git
```

渲染引擎二选一（详见下文[渲染引擎](#渲染引擎)）：

- **`takumi`（默认）**：无浏览器渲染，安装时执行 `uv pip install pytakumi`（或 `uv pip install -e ".[takumi]"`，也可在聊天中发送 `ark安装依赖 takumi`）。
- **`playwright`**：Chromium 截图，takumi 未安装/渲染失败时自动回退，无需配置。

必需 Python 依赖 httpx 已声明在 `pyproject.toml`，core 启动时会通过 AutoInstallDep（默认开启）自动安装。公招标签截图识别依赖 rapidocr 为可选项，管理员可发送 `ark安装依赖 ocr` 安装（多镜像回退，装完即生效）。

正式功能位于 `ArknightsUID/arknightsuid_*`，共享逻辑位于 `ArknightsUID/utils/`，模板与内置素材随 `ArknightsUID/templates/` 发布；`images/` 仅用于本文示例。安装后直接出图，无需运行测试或预览脚本。玩家数据、缓存与下载资源统一保存在 GsCore 的 `data/ArknightsUID/`。

**内置字体**：本地 Playwright 与 Takumi 共用思源黑体 CN Regular（约 8.4 MB）、Noto Color Emoji（约 10.7 MB）和颜文字符号包（约 1.7 MB，覆盖 `꒰˶>ᗜ<˶꒱`、`ദ്ദി˶>𖥦<)`）。系统缺少中文、emoji 或符号字体，或字体 CDN 不可用时，可直接使用随插件发布的内置字体；Playwright 仍需正常安装 Chromium 及其系统依赖。官方来源、固定版本和 SIL OFL 1.1 许可证见 `ArknightsUID/templates/fonts/`。外置渲染继续使用公网可达的字体 CSS。

颜文字字体优先复用已有下载，内置文件缺失时自动补全至 GsCore 数据目录 `data/ArknightsUID/resource/fonts/kaomoji/`（双镜像回退，失败 1 小时后重试）。旧版 `ArknightsUID/templates/fonts/kaomoji/` 中的文件可继续使用，无需迁移。

## 功能

常用命令支持拼音首字母缩写：`ark每日=arkmr`、`ark理智=arklz`、`ark签到=arkqd`、`ark抽卡记录=arkck`、`ark攒抽=arkzc`、`ark公告=arkgg`、`ark面板=arkmb`、`ark公招=arkgz`、`ark公招推荐=arkgztj`、`ark肉鸽=arkrg`、`ark养成=arkyc`、`ark日历=arkrl`、`ark帮助=arkbz`。

### 账号登录（仅私聊；扫码登录可配置放行群聊）

<details><summary>展开/收起</summary>

- `ark绑定 <森空岛凭据>`: 绑定明日方舟账号（凭据为森空岛登录凭据，仅私聊）。
- `ark扫码登录`: 森空岛 APP 扫码登录（100 秒内有效）。默认仅私聊；管理员在插件配置开启「允许群聊扫码登录」（AllowGroupScanLogin）后群内可用——二维码对群内公开，100 秒内任何人扫码都会把 TA 的账号绑到发起人名下，仅建议熟人小群开启。
- `ark登录`（别名 `ark网页登录` / `ark手机登录`）: 手机号短信验证码网页登录（EndUID 同源协议）。bot 发送一条 3 分钟有效的一次性链接，浏览器打开填写鹰角账号手机号获取验证码——手机号与验证码仅提交至网页表单，不经过聊天记录。需管理员在插件配置「网页登录对外地址」（ArkLoginUrl）填写本 core 的对外可达地址（域名/穿透/反代）；**留空时自动回退为扫码登录**。群聊放行与扫码共用 AllowGroupScanLogin 开关（链接同样具有"有效期内任何完成登录的人都绑到发起人名下"的属性，默认仅私聊）。
  链接自创建起 3 分钟内有效，重试不延长时间；未过期会话可在重启后继续。若保存账号时中断，请重新发起登录。短信发送失败同样计入发送间隔和次数。
- `ark删除登录 [UID]`: 解除本插件的指定账号登录；不指定 UID 时解除当前可访问的全部本地及 EndUID 复用账号。EndUID 原记录不变，已解除的 UID 不再被本插件复用，重新登录可恢复。
- `ark查看绑定`：私聊查看与 `ark账号` 相同的账号列表。无参发送 `ark绑定` 可查看网页、扫码和手动绑定方法。
- <details><summary>登录成功回执：账号写入卡（ark绑定 / ark扫码登录 通用，标注默认账号）</summary>

  <img src="images/ark_login.jpg" width="55%">

  </details>

</details>

### 状态查询

<details><summary>展开/收起</summary>

- `ark好友 [账号序号|UID] [页N] [搜索:关键词]`（别名 `ark好友列表` / `ark游戏好友`）：读取当前绑定角色的游戏好友，展示名称、等级、最近在线时间及可用的森空岛昵称；默认跟随 `ark切换`，每页 10 人。`ark好友 2 页2` 查询第二个账号，`ark好友 搜索:博士` 按名称/好友 UID/森空岛昵称筛选。列表缓存 60 秒，UID 遵循隐藏设置；接口明确返回不完整时会给出提示，不视为全量数据。
- `ark头像分类`：查看森空岛官方头像分类，无需绑定账号。
- `ark头像列表 [页码] [分类:N]`（别名 `ark头像目录`）：官方头像缩略图目录，默认明日方舟分类，每页 16 个；例如 `ark头像列表 2`、`ark头像列表 页2 分类:3`。目录缓存 1 小时。
- `ark头像 <ID> [分类:N]`：按目录显示的 ID 查看图片，例如 `ark头像 200232`。

好友数据的字段和显示规则已按原生模型及官方 UI 核对，签名、缓存、命令和错误回执有离线回归；当前开发环境没有绑定账号，好友接口成功响应的包装与服务端分页仍待实号联调。公开头像目录已通过匿名实网读取和渲染验证。

- <details><summary><code>ark账号</code> / <code>ark我的方舟</code>：查看当前可用的明日方舟账号（标注默认账号）</summary>

  <img src="images/ark_accounts.jpg" width="55%">

  </details>
- `ark切换 <序号|UID>`: 设置默认查询账号（多账号用户；不带参数查看当前默认）。
- `ark绑定列表`: 查看记录的明日方舟 UID 与凭据状态。
- <details><summary><code>ark理智</code> / <code>ark便签</code>：理智与基础状态卡（等级/注册天数/持有/剿灭）</summary>

  <img src="images/ark_status.jpg" width="55%">

  </details>
- <details><summary><code>ark每日</code> / <code>ark日常</code>：日常 / 周常 / 剿灭进度卡</summary>

  <img src="images/ark_daily.jpg" width="55%">

  </details>
- <details><summary><code>ark剿灭</code>：剿灭合成玉进度卡</summary>

  <img src="images/ark_campaign.jpg" width="55%">

  </details>
- <details><summary><code>ark基建</code>：基建总览卡——控制中枢/无人机/线索/制造配方/贸易订单/宿舍氛围/训练室专精进度（在训技能图标与名称）与剩余时间/公招槽位状态/低心情干员（换班提醒）；主动查询每次重新拉取玩家数据，不吃缓存</summary>

  <img src="images/ark_building.jpg" width="55%">

  </details>
- <details><summary><code>ark训练室</code>：训练室专精进度卡——受训干员立绘/在训技能图标与专精目标档/协助干员/剩余时间/预计完成时刻（targetSkill 一手字段，进度按目标档 8/16/24h 估算）；主动查询每次重新拉取玩家数据</summary>

  <img src="images/ark_training.jpg" width="55%">

  </details>
- <details><summary><code>ark练度统计</code>：全干员练度统计卡（按职业分组的持有/精二/满级）</summary>

  <img src="images/ark_char_stat.jpg" width="55%">

  </details>
- <details><summary><code>arkBOX</code> / <code>arkBOX分析</code>：BOX 稀有度分布与精英化分析卡</summary>

  <img src="images/ark_box_analysis.jpg" width="55%">

  </details>
- <details><summary><code>ark练度卡 &lt;干员名&gt;</code>：单干员练度卡（当前/满级技能效果、专精点、模组；支持中文全名 / 英文代号 / 唯一前缀 / 别名，如 <code>ark练度卡 42</code>）</summary>

  <img src="images/ark_char_card.jpg" width="55%">

  </details>
- `ark理智 2` / `ark理智 123456789`: 按列表序号或 UID 查询指定账号。
- `ark签到` / `ark签到 2号` / `ark签到 全部`：对默认、指定或自己名下所有账号签到。`ark全部签到` 仍是管理员命令。
- <details><summary><code>ark肉鸽</code> / <code>ark集成战略</code>：查询肉鸽（集成战略）进度——最新期在前、合计通关/收藏小结（数据无结局/难度明细，接口仅此五项）</summary>

  <img src="images/ark_rogue.jpg" width="55%">

  </details>
- `ark肉鸽 界园` 直达单期战绩，`ark肉鸽 界园 第3局 2号` 直达指定账号的单局详情。
- <details><summary><code>ark肉鸽战绩 [期名]</code>：单期肉鸽战绩明细卡——森空岛 App「战绩查询」独立端点（与 <code>ark肉鸽</code> 进度卡不同源）：最高达成难度 / 最高得分 / 声望 / 奖章 / 常用干员 / 最近与收藏战绩（胜负、难度、得分、分队、结局或止步关卡、用时、结算阵容）。期名支持简称与自定义期名（如 <code>ark肉鸽战绩 界园</code>），缺省为最新期</summary>

  <img src="images/ark_rogue_record.jpg" width="55%">

  </details>
- <details><summary><code>ark肉鸽详情 [期名] &lt;#局号&gt; [收藏]</code>：单局战况详情——结局回顾（带官方配色分段）/ 开局与结算阵容 / 藏品清单（图标+名称）/ 层数节点战斗统计 / 用时与种子号。局号见 <code>ark肉鸽战绩</code> 卡上的 #N 标记，加「收藏」查收藏战绩（如 <code>ark肉鸽详情 界园 3</code>、<code>ark肉鸽详情 收藏 1</code>）</summary>

  <img src="images/ark_rogue_run.jpg" width="55%">

  </details>
- <details><summary><code>ark肉鸽敌人 &lt;名字&gt;</code>：肉鸽专用敌人 buff 面板——基础形态数值 + 所属期难度档累积加成（含新手档削减；数据 tomimi.dev 游戏解包，支持精确/前缀/子串匹配；期名支持简称与「X肉鸽」叫法：水月/萨米/萨卡兹/界园/树海等，如 <code>ark肉鸽敌人 汉科 树海 N15</code>；层数增益与交互式全 buff 模拟见 tomimi.dev）</summary>

  <img src="images/ark_rogue_enemy.jpg" width="55%">

  </details>
- `ark卫戍 [序号]`：卫戍协议战绩卡——通关/最速/升金/击杀生涯统计与最佳盟约（森空岛统计每日更新一次）。带干员或盟约名可直达攻略，如 `ark卫戍 维什戴尔`。
- `ark卫戍攻略 [盟约|策略|干员|组合]`：卫戍协议攻略总览卡，或按盟约、初始策略、参战干员查询效果与高赞社区攻略；支持 `+` 多词条 AND 组合筛选（如 `ark卫戍攻略 炎+不屈+阿米娅`）。
- <details><summary><code>ark皮肤</code>：皮肤收集进度卡——已收集/目录/收集率、最近获得（带头像）、未收集清单（skin_table × player_info.skins，按系列排序）</summary>

  <img src="images/ark_skin.jpg" width="55%">

  </details>

</details>

### 抽卡与兑换（鹰角官网 OAuth 链）

<details><summary>展开/收起</summary>

- <details><summary><code>ark抽卡记录</code> / <code>ark抽卡分析</code> [页:N]：增量拉取官方寻访记录并出统计卡——顶部全局摘要（总抽数/六星率/五星率/平均/垫刀），下方按具体卡池分组：每池独立统计抽数/六星/平均/池内垫刀，六星条目含该六星前垫刀数、NEW 与可确认的 UP 标记，同一保底段的五星挂在段末六星下（小黑盒式分段）</summary>

  卡池按最近抽取时间排序，每页展示 3 个池，用 `ark抽卡记录 页:2`（兼容中文冒号 `页：2`）翻页；裸数字仍是 UID/账号序号，不承担分页。

  如果历史同步曾漏页，可执行 `ark抽卡记录 全量`：重新扫描官方仍保留的记录并与本地存档合并。超过单轮 50 页时，之后用普通 `ark抽卡记录` 继续断点补拉；官方已清理且本地未保存的记录无法补回。

  <img src="images/ark_gacha_card.jpg" width="55%">

  </details>
- <details><summary><code>ark导入抽卡 &lt;链接&gt;</code> / <code>ark小黑盒导入 &lt;链接&gt;</code>：小黑盒抽卡导出链接导入（仅私聊）</summary>

  小黑盒 App → 抽卡分析 → 数据管理 → 导出数据并复制链接，把链接发给机器人即可。导入的 UID 必须与当前账号一致；记录与官方增量同步先按池名、时间、位次和干员精确去重，同池同秒同名的跨源记录再按次数一对一合并，官方字段优先。不同秒的记录不猜测合并；保存后自动做一次官方增量同步。链接含完整 UID 与抽卡历史，因此只在私聊受理，插件不会在回复或下载日志中回显；宿主 GsCore 需支持敏感命令日志脱敏，旧版宿主或消息平台可能记录原文。下载走既有安全边界（仅 http/https、拒内网地址、逐跳校验重定向、8MiB 上限）。

  </details>
- `ark兑换码 <码…> [2号|UID:数字|全部]`：空格或换行分隔多个礼包码，默认兑换给当前账号，指定「全部」可对自己名下账号批量兑换。
- <details><summary><code>ark养成 &lt;干员名&gt;</code>：养成材料缺口计算——当前练度到毕业（精2/技能7/专精3/模组满级）所需材料对比仓库持有，支持别名（如 <code>ark养成 42</code>），支持未持有干员从初始练度估算</summary>

  `ark养成 银灰 精2` 只算精英化和技能 7；`ark养成 银灰 精2 3技能 专3 X模 模1` 可指定专精和模组。未写目标沿用毕业口径。多人可用空格分隔；给不同干员指定目标时用分号，例如 `ark养成 银灰 精2；伊内丝 3技能 专3 2号`。材料缺口会附刷图建议，不计干员等级的经验与龙门币。

  <img src="images/ark_cultivate.jpg" width="55%">

  </details>
- <details><summary><code>ark攒抽 [玉:60000] [石:30] [垫刀:20]</code>：攒抽规划——资源折算抽数 + 限定/井概率（按限定寻访模型估算，默认双UP各35%，仅复用同名目标池的本地垫刀，支持 单/十 券、单UP/双UP、天数推演与目标抽数）</summary>

  <img src="images/ark_gacha_plan.jpg" width="55%">

  </details>
- `ark年度 [年份]`: 寻访年度报告——本地记录的年度总抽数/六星率/最长垫刀/最肝月份纯文本总结。
- <details><summary><code>ark十连</code> / <code>ark单抽</code>：寻访模拟——官方概率（6★2%/5★8%/4★50%/3★40%）+ 新池首十抽保底 5★+，每次十连模拟新池首轮，纯本地娱乐（不区分卡池、不累计垫刀），出结果卡</summary>

  <img src="images/ark_gacha_sim.jpg" width="55%">

  </details>
- `ark导出抽卡`: 本地寻访记录导出 JSON 存档文件（info + 逐条记录：时间/池名/干员/稀有度/是否新获；文件发送失败回退摘要文本）。
- <details><summary><code>ark养成计划 &lt;干员名&gt;…</code>：多干员合并养成规划——最多 6 名干员到毕业的材料缺口合并（仓库持有只扣一次）+ 缺口前 5 的直刷 vs 合成建议，出卡</summary>

  <img src="images/ark_cultivate_plan.jpg" width="55%">

  </details>

</details>

### PRTS / Wiki

<details><summary>展开/收起</summary>

- <details><summary><code>arkwiki 词条</code>：查询 PRTS 词条摘要</summary>

  <img src="images/ark_wiki_page.jpg" width="55%">

  </details>
- <details><summary><code>ark干员 干员名</code>：查询干员资料（技能逐级详情含伤害数值、天赋逐阶段与满潜数值；已绑定账号时附「我的练度」——当前技能/专精等级 vs 满级对比、专精训练剩余时间；支持别名，如 <code>ark干员 silverash</code>）</summary>

  <img src="images/ark_wiki_operator.jpg" width="55%">

  </details>
- <details><summary><code>ark面板 &lt;干员名&gt; [精2] [Lv45/满级] [潜6/满潜] [技能2 专3] [X模/无模] [满好]</code>：干员面板模拟——默认取你自己的练度，可指定任意等级/潜能/模组/技能档出最终面板数值与来源拆解（数据 ArknightsGameData）</summary>

  <img src="images/ark_op_panel.jpg" width="55%">

  </details>
- <details><summary><code>ark模组 &lt;干员名&gt;</code>：干员模组详情——类型/解锁条件（精英/等级/好感）/各级属性增量/解锁材料（ArknightsGameData uniequip/battle_equip）</summary>

  <img src="images/ark_module.jpg" width="55%">

  </details>
- `ark语音 <干员名> [关键词]`: 干员中文台词查询（PRTS 语音记录子页，可按标题或内容过滤）。
- <details><summary><code>ark危机合约</code>：危机合约赛季时间线——新旧两制式 18 期全录（名称/起止时间，ArknightsGameData）</summary>

  <img src="images/ark_crisis.jpg" width="55%">

  </details>
- <details><summary><code>ark专精 干员名 [技能2|二技能] [专1|专精2|专三]</code>：技能专精卡——专精效果（描述与初动/消耗/持续）+ 各档材料（材料图标/技能图标）</summary>

  支持正序与倒序两种写法：`ark专精 塔露拉`、`ark专精塔露拉`、`ark塔露拉 专精`、`ark塔露拉专精`；可加筛选 `ark专精 塔露拉 二技能 专三`、`ark塔露拉 二技能 专三 专精`。不写技能展示全部有专精数据的技能，不写专精档默认专三效果 + 三档材料。

  <img src="images/ark_wiki_mastery.jpg" width="55%">

  </details>
- `ark专精材料 干员名` 也可打开同一张专精卡。
- `ark材料 材料名[:目标数量] [2号]`：同屏看当前账号库存、推荐关卡、加工站配方及直刷／合成理智估算。详情用 `ark材料掉率` 或 `ark合成`。
- <details><summary><code>ark敌人 敌人名</code>：查询敌人资料（基础数值、按类型分色的机制区块——技能黄/天赋蓝/能力墨色，含 SP 初始·消耗参数、等级 2 变体数值与独立机制）</summary>

  <img src="images/ark_wiki_enemy.jpg" width="55%">

  </details>
- <details><summary><code>ark关卡 1-7</code>：查询关卡信息、掉落、敌方情报（含 HP/攻/防/抗基础数值）、关卡地图（PRTS 文件）与 PRTS.Map 交互链接；「作战条件」区块统一展示突袭条件（情报+数值差）、磨难/活动环境条件、全息作战矩阵指标（基础每组必选1/锁定指标/附加评分指标）与危机合约词条占位。支持磨难难度关（如 <code>ark关卡 磨难10-10</code>）与全息关（如 <code>ark关卡 全息H5-1</code>）</summary>

  <img src="images/ark_wiki_stage.jpg" width="55%">

  </details>
- <details><summary><code>ark公招 标签1 标签2</code>：公招标签查询及推荐；支持截图和高资、快活、小车等简称</summary>

  输入 1～3 个有效标签时先查交集，组合不成立会提示并列出可用子集；截图和 4 个以上标签直接给推荐。只查交集用 `ark公招查询`。

  <img src="images/ark_recruit.jpg" width="55%">

  </details>
- <details><summary><code>ark公招推荐 标签… / 截图</code>：公招组合推荐——把界面看到的标签全部输入（或直接发公招界面截图，本地 RapidOCR 识别，需 OCR 组件），枚举 1-3 标签组合按价值排行（6★ 保底 / 5★ 保底 / 4★ 保底），每个组合的池内干员**全量列出**；高资组合提示拉满 9 小时；池与标签口径 PRTS 公开招募页同步（资深=5★ 池、高级资深=6★ 池，未选高资时 6★ 不入池）</summary>

  <img src="images/ark_recruit_plan.jpg" width="55%">

  </details>
- <details><summary><code>ark藏品 名字</code>：肉鸽（集成战略）藏品效果查询——跨全期按名聚合、同名去重（数据 ArknightsGameData，图标 tomimi.dev，支持前缀/子串唯一匹配）</summary>

  <img src="images/ark_rogue_relic.jpg" width="55%">

  </details>
- <details><summary><code>ark肉鸽关卡 &lt;关名&gt; [期名] [分支N] [N难度] [紧急]</code>：肉鸽关卡出怪面板——该难度下全体敌人的折算数值与机制（tomimi.dev 开源数据，支持紧急作战折算，如 <code>ark肉鸽关卡 拆东补西 N15 紧急</code>）</summary>

  同名关卡会列出可选分支，如 `ark肉鸽关卡 止变 界园 分支2`。分支编号按关卡 ID 排序，地图与出怪数据对应同一分支；编号不代表难度或紧急模式。可追加 `N15 紧急`。未指定分支时不再默认展示第一张图。

  <img src="images/ark_rogue_stage.jpg" width="55%">

  </details>
- <details><summary><code>ark肉鸽结局 [期名/结局名/关键藏品名]</code>：各期肉鸽（集成战略）结局前置条件——结局名单来自游戏主题表（ArknightsGameData），前置链为内置攻略数据（PRTS 口径人工摘编）：前置解锁 / 达成步骤 / 关键藏品 / 最终关卡与 BOSS。期名支持简称（如 <code>ark肉鸽结局 萨卡兹</code>），也可按结局名（<code>ark肉鸽结局 双王记</code>）或关键藏品名反查（<code>ark肉鸽结局 巴别塔誓言</code>）；新 DLC 结局上线后攻略数据随版本更新</summary>

  <img src="images/ark_rogue_ending.jpg" width="55%">

  </details>
- <details><summary><code>ark日历</code>：活动 / 卡池日历</summary>

  <img src="images/ark_calendar.jpg" width="55%">

  </details>

</details>

### 活动与推送（PRTS + 森空岛 web + 一图流）

- `ark活动进度 [活动名] [2号|UID:数字]`：查询当前绑定账号的普通活动关卡通关数/总数与百分比，活动名可选；每次查询刷新森空岛玩家数据。该数据不包含活动领奖、商店或蚀刻章套组明细。
- `ark活动战绩 [玩法] [2号|UID:数字]`：引航者试炼档位/关卡、保全派驻最高进度、生息演算生存与营地摘要。可按玩法名过滤；肉鸽单局详情继续使用 `ark肉鸽战绩` / `ark肉鸽详情`。

<details><summary>展开/收起</summary>

- <details><summary><code>ark活动</code> / <code>ark活动列表</code>：与 <code>ark日历</code> 同一张卡，含活动、卡池和维护时间</summary>

  <img src="images/ark_calendar.jpg" width="55%">

  </details>
- <details><summary><code>ark公告 [编号]</code>：明日方舟官方公告列表（森空岛 web 端，含链接）；带编号查看对应公告正文卡片（段落按原帖顺序还原）</summary>

  <img src="images/ark_announce.jpg" width="55%">

  <img src="images/ark_announce_detail.jpg" width="55%">

  </details>
- <details><summary><code>ark刷图推荐 [主线|别传|限时活动|资源收集]</code>：关卡效率榜（一图流 spm，默认三组混排）</summary>

  <img src="images/ark_stage_rank.jpg" width="55%">

  </details>
- <details><summary><code>ark材料掉率 &lt;材料名&gt;</code>：材料掉落关卡统计——每把期望件数、单件期望理智、样本量（一图流 COS 掉落矩阵，样本至少 300 才收录）</summary>

  <img src="images/ark_drop_rate.jpg" width="55%">

  </details>
- <details><summary><code>ark合成 &lt;材料名&gt;</code>：加工站合成树——产出/龙门币/子材料递归展开（ArknightsGameData workshopFormulas）</summary>

  <img src="images/ark_craft.jpg" width="55%">

  </details>
- <details><summary><code>ark计划 &lt;材料:数量 …&gt;</code>：刷图规划——每个目标的直刷关卡（期望理智/把数） vs 合成路径（叶子材料成本）对比与合计理智</summary>

  <img src="images/ark_farm_plan.jpg" width="55%">

  </details>
- `ark订阅 [2号]` / `ark我的订阅`：查看个人提醒、发送位置与当前会话的活动和公告订阅。`ark订阅日常 [2号] [含签到]` 批量开启选中账号的理智、训练、剿灭和基建提醒；已有订阅及设置保留。`ark退订日常 [2号]` 关闭该账号的全部个人提醒。
- `ark订阅剿灭 [序号|UID]` / `ark取消订阅剿灭`: 剿灭周提醒——每周五 20:00 检查本周合成玉，未拿满提醒一次。
- `ark订阅方舟活动` / `ark取消订阅方舟活动`: 群聊订阅推送——新活动 / 新卡池 / 新公告自动通知（30 分钟轮询）。
- `ark订阅公告` / `ark取消订阅公告`: 官方公告专项推送（群聊/私聊均可）——仅推送新公告详情卡图片（与 ark公告 N 同版式，含正文配图与超长原图；渲染失败自动降级为封面图/文字），订阅时播报最近公告，与「ark订阅方舟活动」互不影响（共用轮询间隔配置）。
- `ark订阅理智 [序号|UID]` / `ark理智推送`: 理智回满推送——回满时提醒一次，用理智后自动恢复提醒（10 分钟轮询，可多账号分别订阅）。
- `ark取消订阅理智 [序号|UID]`: 取消理智回满推送（不带参数取消全部）。
- `ark订阅训练 [序号|UID] [提前量]` / `ark训练推送`: 专精训练推送——订阅时即时播报当前在训干员与剩余时间（「剩约5小时2分完成，预计 08-30 14:23 到点」）；剩余时间进入提前量窗口（如 `ark订阅训练 5小时`，默认 1 小时）时预警一次「还剩约X小时Y分完成」，完成后再提醒一次；更换干员开启新一轮后自动恢复（10 分钟轮询，支持多账号分别订阅）。
- `ark取消订阅训练 [序号|UID]`: 取消专精训练推送（不带参数取消全部）。
- `ark订阅基建 [序号|UID]` / `ark基建推送`: 基建事件推送——无人机回满 / 贸易订单满 / 干员心情过低待换班 / 公招完成可领取，各提醒一次，处理后自动恢复（15 分钟轮询，支持多账号分别订阅）。
- `ark取消订阅基建 [序号|UID]`: 取消基建推送（不带参数取消全部）。
- `ark订阅签到 [序号|UID]` / `ark自动签到`: 每日自动签到——每天 08:05 自动完成森空岛签到并回报结果（今日已签静默，失败会提示手动重试）。
- `ark取消订阅签到 [序号|UID]`: 取消自动签到（不带参数取消全部）。
- 凭据失效主动提醒：任一订阅轮询发现登录态不可用时，提醒一次「请重新 ark绑定」（7 天冷却，防刷屏）。

</details>

### 个性化与娱乐

<details><summary>展开/收起</summary>

- `ark别名 <别名>=<干员名>` / `ark别名列表` / `ark别名删除 <别名>`: 用户自定义干员别名，对 ark干员/面板/养成/练度卡/模组 生效（优先级高于内建别名）。
- `ark别名 小园=界园` 也能设置期名别名；`ark别名列表` 分区显示，`ark别名删除` 可删除两类。
- `ark肉鸽别名 <别名>=<期名>` / `ark肉鸽别名列表` / `ark肉鸽别名删除 <别名>`: 用户自定义肉鸽期名（如 `ark肉鸽别名 树海=沉沦者的黑流树海`），对 ark肉鸽敌人/ark肉鸽关卡/ark肉鸽结局 的期名参数生效（优先级高于内建期名）。
- <details><summary><code>ark抽签</code>：明日方舟主题每日运势卡（同人一天固定；同行干员带初始头像与星级，纯娱乐）</summary>

  <img src="images/ark_fortune.jpg" width="55%">

  </details>
- `ark帮助搜索 <关键词>`: 按关键词检索命令（如 `ark帮助搜索 肉鸽`）。

</details>

### 帮助

<details><summary>展开/收起</summary>

- <details><summary><code>ark帮助</code>：两级帮助——无参为总览卡（核心命令 + 分组目录），<code>ark帮助 &lt;分组名/序号&gt;</code> 看单组明细（如 <code>ark帮助 肉鸽</code>），<code>ark帮助 全部</code> 看全量命令卡</summary>

  <img src="images/ark_help_overview.jpg" width="55%">

  </details>

- <details><summary><code>ark下载资源 [分类]</code>（管理员）：批量预下载全部渲染图片</summary>

  各卡片渲染的图片（干员头像/立绘、技能/模组/物品/敌人图标、关卡地图等）默认惰性下载，首次查询会慢。此命令按当前游戏数据表一次性预下载全集：已存在的图片直接跳过（并刷新保留时间），因此**重跑只补新增 diff**，建议每月跑一次（缓存清理按 30 天保留过期文件）。进度不逐类刷屏，全部跑完后以一条**转发消息**汇总各分类统计与总结发回（平台不支持转发时自动退回纯文本）。

  可选分类参数（不带则全部）：`头像`、`立绘`、`技能`、`职业`、`物品`、`敌人`、`模组`、`地图`、`肉鸽地图`。其中立绘体积最大，可单独执行 `ark下载资源 立绘`。附加「校验」参数（如 `ark下载资源 校验`）进入存量校验模式：已存在的文件逐个做图片结构校验，损坏或 0 字节残档删除后自动重下——普通模式下存量坏档不会被发现。日常使用的惰性下载链自带自愈：缓存文件打不开时会删除重下一次，不会永久无图。

  </details>

- <details><summary><code>ark安装依赖 [名字]</code>（管理员）：兜底补装插件依赖</summary>

  依赖通常由 core 启动时自动安装（AutoInstallDep 读 <code>pyproject.toml</code>，多镜像回退）。自动安装失败（镜像不可达 / 关闭了自动安装等）时用本命令在聊天内补装：白名单限定本插件声明的依赖（<code>ark安装依赖 ocr</code> 装 RapidOCR、<code>ark安装依赖 takumi</code> 装 pytakumi），不接受任意包名；目标包均为惰性导入，装完即生效无需重启。不带参数发送可查看各依赖安装状态。

  </details>

</details>

## 说明

本插件**优先使用自有森空岛登录**（`ark绑定`/`ark扫码登录`）。本地账号凭据缺失或确认失效时，仅复用同 UID 的 EndUID 登录态；无本地账号时，可读取 EndUID 的明日方舟账号。网络错误不会触发账号或登录来源切换；`ark绑定列表` 会标注实际来源。已设定的默认账号不可用时会提示重新选择，不会自动切换至其他账号。

凭据复用范围：

- 自有登录凭据或 EndUID 的登录态会作为接口请求凭据使用。
- 接口缓存登录态失效时会自动刷新。
- 其他可复用登录态仅在内部使用，不会在命令输出中展示。

安全约束：命令回复、帮助和 README 都不会输出森空岛登录凭据或接口缓存登录态明文；绑定/登录命令仅在私聊可用（群聊会被拒绝并提示），扫码登录可由管理员开启「允许群聊扫码登录」放行群聊（默认关）。

## 渲染引擎

本地 HTML→图片渲染支持两种引擎（配置项 `RenderEngine`，外置渲染不受影响）：

- **`takumi`（默认）**：[pytakumi](https://github.com/KimigaiiWuyi/pytakumi) 无浏览器渲染，进程内完成，无 Chromium 常驻内存。安装：`uv pip install pytakumi`（或 `uv pip install -e ".[takumi]"`）。系统存在 Noto Sans CJK 时自动注册供中文渲染；字体与部分 CSS 效果可能与 Chromium 不同。
- **`playwright`**：Chromium 截图，作为 takumi 未安装/渲染失败时的自动回退（无需配置）。

卡片设计宽为 560 CSS px；实际 JPEG 宽度由 `RenderScale` 决定：1/2/3 倍对应 560/1120/1680px，默认 2 倍。长卡高度随内容变化；状态卡保持 1000:640 的设计比例，仅有像素取整差异。模板约定 `body` 无 margin、`.container` 顶格。

两种引擎的字体、装饰和部分留白存在差异，不保证画面或高度完全相同。渲染耗时也受内容、倍率及字体/素材加载影响。

## 丨其他

+ 本项目采用 [GNU GPL v3.0](LICENSE) 开源许可证。

+ 使用本插件视为同意提供用户凭据，用户凭据仅用于查询游戏数据。使用本插件造成的任何数据滥用行为与作者无关。


## 致谢

- [EndUID](https://github.com/Loping151/EndUID) · [Loping151](https://github.com/Loping151) — 151 很棒的，咕咕嘎嘎
- [arknights-plugin](https://github.com/gxy12345/arknights-plugin) — 功能对标与鹰角 OAuth 抽卡链参考
- [gsuid_core](https://docs.sayu-bot.com/) — 插件运行核心
- [PRTS Wiki](https://prts.wiki/) — 词条/关卡/公招数据与图片资源
- [tomimi-dev](https://github.com/tanch-p/tomimi-dev) — 肉鸽藏品与敌人数据
- [Kengxxiao/ArknightsGameData](https://github.com/Kengxxiao/ArknightsGameData) — 游戏数据表镜像
- [一图流](https://ark.yituliu.cn/) — 攒抽规划折算与保底口径参考
- [pytakumi](https://github.com/KimigaiiWuyi/pytakumi) — takumi 渲染引擎

