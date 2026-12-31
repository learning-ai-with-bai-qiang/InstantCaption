# Fork 维护说明

本仓库 fork 自 [zmxhot/InstantCaption](https://github.com/zmxhot/InstantCaption)（Apache-2.0），保留完整 Git 历史与上游 LICENSE/NOTICE。

**维护目标**：修复官方公开版的交互缺陷与翻译竞态问题，自用并可分享；不对上游做无关重构，差异保持最小，便于日后同步与回赠。

commit 使用 Conventional Commits 风格（`fix:` / `feat:` / `chore:`），一个改造可以拆多个 commit。

---

## 差异清单

状态含义：**fork only** = 只在本 fork 存在、不回赠；**可回赠** = 对上游同样有价值，适当时单独开 PR。

| commit | 涉及文件 | 性质 | 原因 | 状态 |
|---|---|---|---|---|
| `739805f` | `app/build.gradle` | 私有定制 | `applicationId` 改为 `com.localcaption.instant.fork`，与官方版共存安装 | fork only |
| `739805f` | `FloatingCaptionPanel.java`、`FloatingCaptionOverlay.java` | 交互改进 | 悬浮窗顶栏加 `A−`/`A+`/原文/设置快捷控制；去掉固定标题「● 瞬译 · 拖至边缘隐藏」；源文与译文相同时不重复显示 | 可回赠 |
| `739805f` | `MainActivity.java` | 交互改进 | 全屏只显示当前一句，完整历史留在主界面；去掉「● 实时草稿」标签；译文未回时先显示识别原文而非「正在翻译…」占位 | 可回赠 |
| `739805f` | `CaptionService.java` | 交互改进 | 语言方向为同一语言时提示「未翻译（原文直出）」 | 可回赠 |
| `739805f` | `AppearanceActivity.java` | 文案 | 悬浮字幕开关说明改为新交互 | 可回赠 |
| `c93a83d` | `FloatingCaptionOverlay.java` | 修 bug | 快捷按钮命中判定用 `getGlobalVisibleRect`（窗口坐标）比 `rawX/rawY`（屏幕坐标），悬浮窗不在原点时永远点不中；改用 `getLocationOnScreen` | 可回赠 |
| `c93a83d` | `CaptionState.java`、`LocalEngine.java`、`CaptionService.java`、`MainActivity.java` | 修 bug | 流式翻译竞态：识别草稿每次变化把 `revision` 加一，在途翻译被 superseded 作废、旧 revision 译文被丢弃，只有停顿才出中文。改为不中途中止在途翻译、旧 revision 译文先显示后覆盖、悬浮窗优先显示最近一条已有译文的句子 | 可回赠 |

## 上游基线

- 当前跟随上游 commit：`72c64c6`（2026-10-18，上游 1.20.1-beta.1 发布时点），本地 tag：`upstream-base-72c64c6`。
- 自有改动即 `git diff upstream-base-72c64c6..HEAD`，是本文件台账的唯一权威范围。

## 同步与回赠

- 同步：`git fetch` 上游后把自有 commit rebase 到新基线，按上表逐条适配；同步完成后打新 tag（`upstream-sync-YYYYMMDD`）并更新本文件基线一节。
- 冲突取舍：功能性的改动吃上游，私有定制（包名等）保留本 fork；上游已修复同类问题的条目，在上表状态里记上游 commit 后可删行。
- 回赠：从上游目标分支新建 PR 分支，只挑状态为「可回赠」的 commit，PR 描述附根因与验证方式；`fork only` 条目永不进入回赠分支。
- 回赠验证：仅接受已运行 app-debug 构建并确认修复生效的变更。
