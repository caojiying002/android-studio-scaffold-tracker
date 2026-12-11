# Android Studio 脚手架模板追踪器

## 用途

本仓库用于追踪 **Android Studio「New Project」向导生成的官方脚手架模板**随版本迭代的结构变化。

每次 Android Studio 发布新的 stable 版本后，用向导重新创建同名项目并提交。通过 Git 历史，
可以直观地看到每个版本之间模板的差异，包括目录结构、Gradle 配置、依赖版本
（AGP / Gradle / Kotlin / Compose BOM 等）、默认 `compileSdk` / `targetSdk` / `minSdk`
等方面的变化。

核心思路：只改变「Android Studio 版本」这一个变量，其余全部用向导默认值。

## 固定的向导选项

为保证每次重建的 diff 只反映 Android Studio 自身的变化，向导里的每一项都固定如下，
**不做任何手动修改，不接受创建后弹出的任何升级提示**：

| 选项 | 取值 |
|---|---|
| 模板分类 | Phone and large screens |
| 模板 | **Empty Activity**（Create a new empty activity with Jetpack Compose） |
| Name | `My Application` |
| Package name | `com.example.myapplication` |
| Save location | 默认（与项目同名的目录） |
| Minimum SDK | **向导默认值**（当前为 API 24 "Nougat"; Android 7.0，此默认值本身也是追踪对象） |
| Build configuration language | Kotlin DSL (`build.gradle.kts`)（默认） |

> 说明：Empty Activity 模板仅支持 Kotlin，无语言选择项；版本目录（`gradle/libs.versions.toml`）
> 现已强制启用，无对应勾选项。

## 更新流程

1. 删除除以下文件之外的所有内容：
   - `.git/`
   - `.android-studio-version`
   - `README.md`
2. Android Studio → **New Project**，按上方「固定的向导选项」填写，Finish
3. 等待首次 Gradle Sync 完成，**不做任何手动改动**
4. （可选）编译一次 debug APK 验证模板可用，然后 **Build → Clean Project** 清除编译产物
5. 更新 `.android-studio-version`（内容为 About 对话框「Copy and Close」的文本）
6. 在下方版本历史表格中追加一行（可选，`git log` 本身即是最准确的记录）
7. 检查根 `.gitignore`：Android Studio 会在重建时覆盖它，把末尾手工添加的 `/.idea/` 一段补回去
8. `git add -A` 后检查 `git status`，确认没有意外文件，然后提交
   - message 格式：`chore: recreate project with Android Studio <版本>`，`<版本>` 直接照抄
     About 对话框标题栏，例如：`chore: recreate project with Android Studio Quail 3 | 2026.1.3 Patch 1`
9. 若本次重建除 `.android-studio-version` 外没有任何 diff，则跳过该版本、不提交

## 版本历史

| Android Studio 版本 | Build | 提交时间 |
|---|---|---|
| Quail 3 \| 2026.1.3 Patch 1 | AI-261.26222.65.2613.16025427 | 2026-09-03 |
| Quail 4 \| 2026.1.4 | AI-261.26222.65.2614.16204760 | 2026-09-03 |
| Rabbit 1 \| 2026.2.1 | AI-262.9437.185.2621.16467767 | 2026-10-21 |
| Rabbit 2 \| 2026.2.2 Patch 3 | AI-262.10968.63.2622.17032966 | 2026-12-11 |
| Rabbit 3 \| 2026.2.3 | AI-262.10968.63.2623.17128235 | 2026-12-11 |

## 说明

- 本仓库不用于实际开发，仅作模板变更记录；所有代码为 Android Studio 向导自动生成
- `.android-studio-version` 记录当前对应的 Android Studio 版本
- 始终在同一环境下生成（本仓库固定为 Linux + Android Studio 自带的 JBR），
  以避免 `gradlew` 可执行位、`.bat` 换行符等因环境而异
- 与 `flutter create .` 不同，Android Studio 没有生成模板的官方命令行，只能走 GUI 向导，
  且部分默认依赖版本可能在创建时联网拉取，第三方精确复现的能力有限——以 Build 号为准
- **不追踪 `.idea/`**：根 `.gitignore` 末尾手工加了 `/.idea/`。`.idea/` 里的文件由
  Android Studio 在不同时机陆续写入（VCS 集成、运行配置、打开文件等），且 AS 会在
  后台自动 `git add`，抓取时机不同就会产生与 AS 版本无关的噪声 diff
- `gradle/wrapper/gradle-wrapper.properties` 首行是生成时间戳注释，每次重建都会变化，
  属已知噪声，保持原样提交
- 如需对比两个版本的差异，直接通过 Git 历史查看对应 commit 的 diff 即可
