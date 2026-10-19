# HANDOFF：会话交接（新对话先读这份）

> 用途：记录**会话状态** —— 做完什么、什么没做、下一步从哪开始。**这不是项目文档**。
> 生成时间：2026-10-16（会话结束前）；**最后一次刷新：2026-10-17（autoMask 语义修正 + 手动旋转图层/数字可输入已并入 v1.1.0）**。项目文档在 `docs/DEVELOPER.md`（为什么/怎么改）、`docs/INTERFACE.md`（冻结契约）、`docs/PLAN.md`（决策与验收）。

---

## 0. 三十秒现状（2026-10-17 更新）

- **插件可用**：`plugin/` 与装机目录**逐文件哈希一致（不一致 0 个）**，每次改完都跑 `pwsh -NoProfile -File .\reinstall.ps1`（脚本自己关 PS，用户已授权）。
- **代码与 GitHub 同步**：`main` 最新提交见 `git log -1`（当前内容＝强行停止 + 重复抠图先删旧蒙版 + 换背景删除旧层，另含 v1.1.0 的自动摆正/手动旋转/数字可输入）；Release **`v1.1.0`**（tag 每次强制重打到最新提交，资产 `dist/ecom-psimage-v1.1.0.zip`）。推远端要带代理（端口按本机 Clash 设置，例如 `HTTPS_PROXY=http://127.0.0.1:<端口> git push origin main`；本机无 upstream，必须写明 `origin main`）；`verify/`、`local-only/`、`dist/` 不进仓库。
- **离线自检**（全部 0 失败）：`verify/straighten-apply-check.js` 168 项、`straighten-math-check.js` 28 用例/143 断言、`straighten-multi-check.js` 8 项、`verify/cutout-refine-check.js` 30 项、`verify/cutout-automask-check.js` 19 项（`verify/mask-analyze.js`、`mask-frame-check.js` 需要命令行参数，不带参数退出码 2 属正常）。
- **本会话最新一笔修复**（用户 m05345，三个诉求，详见 `docs/INTERFACE.md` §15.5）：
  1. **「强行停止」按钮**（日志区）：`ps.abortNow()/resetAbort()/isAborted()`，`run()` 重试循环与等待后各检查一次 → 立刻收手；不动 `busy`（由正在跑的步骤自己 finally 收尾）。已发出的命令不回滚。
  2. **重复抠图卡死→PS 崩溃**：根因是图层已有蒙版时 `make(revealSelection)` 被回「命令"建立:"当前不可用」，被当成"宿主忙"整条链重跑 6 次。修法：`cutout.remove()` 跑链前先 `hasUserMask` → 有就 `delete` 掉（删不掉直接失败，绝不硬跑）。
  3. **换背景改成删除旧层**：`backdrop.setSolid()` 之前是隐藏（`hiddenIds`），现改为删除（`deletedIds`），两种 delete 形态 + `layerExistsById` 回读确认。

---

## 1. 环境事实（新对话必须知道）

| 项 | 值 |
|---|---|
| 项目根 | `<插件仓库根目录>` |
| 装机目录 | `%APPDATA%\Adobe\UXP\Plugins\External\com.ecom.psimage\` |
| 真机日志 | `%APPDATA%\Adobe\UXP\PluginsStorage\PHSP\27\External\com.ecom.psimage\PluginData\ecom-debug.log` |
| 远端仓库 | `https://github.com/xiaozhidgg/Adobe-Photoshop-2026-E-comm-Image-Plugin`（本地 `.git/config` **无 token**） |
| 网络 | 直连 GitHub 超时，**必须走 Clash 代理 `http://本地代理端口`** |
| GitHub 凭证 | 会话里出现过的那枚 PAT 已建议吊销、临时 token 文件已删 → **推送前需要用户重新提供凭证** |
| Photoshop | 27.1；装机 / 换代码前**必须完全退出 PS** 再启动 |
| 回归命令 | `node --check` 全部 `plugin/` 与 `plugin/src/*.js`；`node verify/straighten-apply-check.js`（168）、`verify/straighten-math-check.js`（143 断言）、`verify/straighten-multi-check.js`（8）、`verify/cutout-refine-check.js`（30）、`verify/cutout-automask-check.js`（19）—— 期望**全 0 失败** |
| 调研克隆产物 | `%TEMP%\uxp-survey\`（9 个 shallow clone，可删） |

---

## 2. 本次会话做了什么

1. 修「调尺寸时图层是锁住状态导致插件卡住」：`plugin/src/ps.js` 增 `domFindLayerById` / `layerLockInfo` / `ensureUnlocked`，`plugin/src/compose.js` 缩放居前先解锁，`run()` 退避循环加一次性锁探测 → 文档 §18。✅ 已装机，**待真机复测**。
2. 加「导出可自选输出目录」：`ps.pickFolder(initialDomainName)`（`localFileSystem.getFolder`）+ 面板「输出目录 / 选择… / 清除」 → 文档 §19。✅ 已装机。
3. 烘焙图层蒙版（`applyUserMask` 候选表 + 回读确认；失败不再掐死流程）→ 文档 §16/§17。✅ 真机已验证（日志 `应用蒙版生效形式 = delete+apply`）。
4. GitHub 上传 + `一键安装.bat` / `一键卸载.bat` + Release `v1.0.0`。
5. 调研同类开源插件 → `docs/RESEARCH-plugins.md`；自动摆正 / 透视矫正方案 → `docs/PLAN-straighten.md`（含多物体一节）。

---

## 3. 没做的事（新对话的候选，按建议顺序）

1. **只读探针（推荐第一步，零风险）**：只写日志报告 θ / 四角 / 拟合残差 / 透视比 / 建议动作，并**真机回读** `lensCorrection`、`cameraRaw`、`transform quad` 三个事件名是否可用、参数键名是什么。做法见 `docs/PLAN-straighten.md` §9。**不要在这一步改画面。**
2. 用户**未采纳**的 3 条代码改进（清单在 `docs/RESEARCH-plugins.md` §4）：① `run()` 统一错误断言（`PixelRunner commands.js` 的 `assertBatchPlaySucceeded`）② `menu.js` 本地化菜单标题扫 commandID ③ PS 串行锁（ps-banana 思路，**注意其 GPL-3.0 代码不可抄**）。
3. 摆正分档推进：A 档（旋转）→ B 档（透视）→ D 档（多物体）；每档都要真机复测。
4. 真机验收欠账：① 锁住图层时不再卡住 ②「选择…」输出目录 ③ 卸载 → 安装的逐文件哈希核对（需 PS 完全退出）。

---

## 4. 踩坑速查（省一次返工）

- **`stringIDToTypeID` 会凭空造 ID**：事件名写错当时不报错，PS 执行时才回「命令"<未知的>"当前不可用」→ 新描述符一律**候选表逐个试 + 回读确认**（范例：`plugin/src/ps.js` 的 `applyUserMask`）。
- 「当前不可用」有**三种**含义：PS 真忙（退避重试）/ 名字错（回 `<未知的>`）/ **图层锁定**（先解锁，文档 §18）。
- **别用「停用蒙版」表达「不烘焙」**（用户 m04531）：蒙版停用后图层整层不透明（画面还是原图），且 PS 会拒后续 `set userMaskFeather`（`命令"设置"当前不可用`），被长预算反复退避 ⇒ 一键流程看起来卡死。语义是：抠图一律建好并**保持启用**蒙版，面板开关只决定后面的「应用蒙版」步骤是否烘焙。`verify/cutout-automask-check.js` 用「所有描述符里没有 `userMaskEnabled:false`」钉住。
- **重复抠图前必须先删旧蒙版**（用户 m05345）：图层已有蒙版时 `make(userMaskEnabled:…)` 会回「命令"建立:"当前不可用」，而它**看起来像"宿主忙"** → `run()` 会把 `rasterize+autoCutout` 整条链重跑（真机 6 次 × 5s 退避，大图上直接把 PS 拖崩）。教训：破坏性链的任何重试都必须先排除"状态不满足"，不能只靠 `BUSY_RE` 匹配错误文本。
- **命令成功 ≠ 生效**：必须回读。读蒙版用整层 `get` + `hasKey('userMaskEnabled')`（其**布尔值**才是判据）；按通道引用读蒙版在 PS 27.1 恒报「程序错误」，不可用作判据。
- **ExtendScript DOM 句柄会失效**：必须**重新取对象**再读（别复用手里的 `L.mask`）。
- 可选步骤失败只 `log("warn", ...)` 继续，**不得掐死一键流程**（文档 §17）。
- 装机 / 换代码前必须**完全退出 PS**（PS 退出时会重写自己的注册文件）。

---

## 5. 给新对话的第一句话（可直接粘贴）

> 先读 `docs/HANDOFF.md`、`docs/PLAN-straighten.md`（§8 多物体、§9 只读探针）、`docs/RESEARCH-plugins.md`，然后按 §9 做**只读探针**（只写日志、不改画面）。
