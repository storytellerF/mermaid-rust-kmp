# mermaid-rust-kmp

`mermaid-rust-kmp` 为 [mermaid-rs-renderer](https://crates.io/crates/mermaid-rs-renderer) 提供 Kotlin Multiplatform 绑定。在 Android 和 JVM 上通过 Rust 原生库，在 Kotlin/Wasm 上通过 WebAssembly，将 Mermaid 文本渲染为 SVG 字符串。

## 支持的平台

| 平台 | 状态 |
| --- | --- |
| Android | API 26+ |
| JVM / Desktop | Linux x86_64、Windows x86_64、macOS 15+（Intel 和 Apple Silicon） |
| Kotlin/Wasm 浏览器 | 已支持 |
| Kotlin/JS | 尚不支持原生渲染 |
| iOS | 尚不支持原生渲染 |

[0.0.1-alpha6](https://github.com/storytellerF/mermaid-rust-kmp/releases/tag/v0.0.1-alpha6) 包含表中列出的四种桌面原生库。早期版本 `0.0.1-alpha2` 的桌面支持仅限 Linux x86_64。

## 添加依赖

从 Maven Central 添加 Kotlin Multiplatform 依赖。可用版本见 [Maven Central](https://central.sonatype.com/artifact/io.github.storytellerf/mermaidffi-kmp)。

```kotlin
implementation("io.github.storytellerf:mermaidffi-kmp:<version>")
```

将依赖添加到每个需要渲染图表的 source set。例如，Android 和 JVM 可以共用一个 source set：

```kotlin
kotlin {
    sourceSets {
        val jvmAndAndroidMain by creating {
            dependsOn(commonMain.get())
            dependencies {
                implementation("io.github.storytellerf:mermaidffi-kmp:<version>")
            }
        }
        androidMain { dependsOn(jvmAndAndroidMain) }
        jvmMain { dependsOn(jvmAndAndroidMain) }
    }
}
```

Kotlin/Wasm 目标使用与 Maven 依赖同版本的 npm 包。预发布版本可在 [npm 的版本列表](https://www.npmjs.com/package/mermaid-ffi-wasm?activeTab=versions) 中查看。

```kotlin
wasmJsMain.dependencies {
    implementation("io.github.storytellerf:mermaidffi-kmp:<version>")
    implementation(npm("mermaid-ffi-wasm", "<version>"))
}
```

## 使用

从 `com.storyteller_f.mermaid_kmp` 导入函数，传入 Mermaid 语法，即可获得 SVG 文本。

```kotlin
import com.storyteller_f.mermaid_kmp.renderMermaid

val svg = renderMermaid(
    """flowchart LR
        A[Start] --> B{Decision}
        B -->|Yes| C[OK]
        B -->|No| D[Cancel]
    """.trimIndent(),
)
```

可用 API：

- `renderMermaid(input)`：使用默认选项渲染。
- `renderMermaidWithSpacing(input, nodeSpacing, rankSpacing)`：调整节点间距和层级间距。
- `renderMermaidClassicTheme(input)`：使用 Mermaid 默认的 classic 主题渲染。

从 0.0.1-alpha6 起，三个函数都会将底层渲染器返回的错误作为异常抛出。在 UI 或服务边界捕获异常，并向用户提供有帮助的错误信息。

## 示例应用

[`sample/`](./sample) 是 Compose Multiplatform 应用，包含 Android、Desktop、Web（JS/Wasm）和 iOS 入口，提供 Mermaid 编辑器并显示生成的 SVG 文本。

运行和测试命令见 [示例应用指南](./sample/README.md#运行应用)。

示例的 iOS 和 Kotlin/JS 目标显示“Native rendering not yet supported”提示。Wasm、Android 和 JVM 目标会调用本库。

示例界面默认跟随系统或宿主的浅色、深色主题，切换时保留编辑内容和渲染结果。主题仅影响控件、页面背景与 SVG 源码文字，不修改生成的 SVG 或 Mermaid 图形主题。

源码构建、验证和发布说明见 [DEVELOPMENT.md](./DEVELOPMENT.md)。
