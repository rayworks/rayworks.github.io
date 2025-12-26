---
layout: post
title: Android15 Edge-to-edge
excerpt_separator:  <!--more-->
tags:
  - code
  - Edge-to-Edge
  - inset
  - syntax highlighting
---

## Edge-to-Edge 模式

按默认行为，app布局在状态栏的以下，底部导航栏的之上。而状态栏和底部导航栏一起常被称为系统栏(system bars)。
为了更好地利用手机屏幕空间，启用该模式使得 app window 能够扩展延伸到整个屏幕, app可以布局在system bars之后，为用户提供沉浸式的交互体验。

一般可以通过以下步骤来实现：

### 1.请求全屏布局

```
view.systemUiVisibility =
    // Tells the system that the window wishes the content to
    // be laid out at the most extreme scenario.
    View.SYSTEM_UI_FLAG_LAYOUT_STABLE or
    // Tells the system that the window wishes the content to
    // be laid out as if the navigation bar was hidden
    View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
```

在SDK 30+后上面的方法已经标注为`deprecated`, 可以采用更新的方法设置(AndroidX v1.5.0+):


// Tell the window that we (the app) want to handle/fit any system
// windows (and not the decor)

`WindowCompat.setDecorFitsSystemWindows(window, false)`

### 2.更改system bar 颜色

For Android 10+ (SDK 29+)
```
<!-- values-v29/themes.xml -->
<style name="Theme.MyApp">
    <item name="android:navigationBarColor">
        @android:color/transparent
    </item>

    <!-- Optional, if drawing behind the status bar too -->
    <item name="android:statusBarColor">
        @android:color/transparent
    </item>
</style>
```

系统将会为底部导航栏实现：

1）动态颜色适配（Dynamic color adaptation）

2）半透明幕布设置（Translucent scrim） Android 10+

设置Android 10+ 禁用以上系统栏保护

`android:enforceNavigationBarContrast='false'` OR
`android:enforceStatusBarContrast='false'`

### 3.处理与系统UI的重叠问题

#### 使用`fitSystemWindow`

使用 `fitsSystemWindows` 自动处理系统UI的问题，常用的方式有：

```
<androidx.coordinatorlayout.widget.CoordinatorLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true">
    <!-- Child views here -->
</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

**不足之处**：
如果使用`Fragment`或是采用了动态布局，在fragment的事务操作或是view的层级变化时，它可能不会正确地处理UI的变化。


#### WindowInsets (SDK 20+)

WindowInsets 代表的是window 上被系统UI元素遮挡的区域，包括 状态栏status bar, 系统底部导航栏navigation bar, 挖空屏(notches)，屏幕圆角，以及键盘（IME）。它针对不同类型的系统overlay，提供了对应的内衬(inset)值（Insets 对象中的left, top, right, bottom数值)，使得应用程序能动态地调整布局。

`Inset`在Android中的定义为class `WindowInsets`, 在androidx 包中对应的class 为`WindowInsetsCompat`。最常见的inset 类型有状态栏，导航栏，以及键盘。

一般的用法如下：
```
ViewCompat.setOnApplyWindowInsetsListener(this) { v: View, insets: WindowInsetsCompat ->
    val statusBar = insets.getInsets(WindowInsetsCompat.Type.systemBars())
    v.setPadding(statusBar.left, statusBar.top, statusBar.right, statusBar.bottom)
    // Return the insets so that they keep going down the view hierarchy
    insets
}
```
注意：如果是针对 `ViewGroup` 来操作，很可能也需要对其设置 `android:clipToPadding="false"`，以便扩大滑动显示的区域。


而在 Compose UI 中，我们可以按如下策略进行适配：

* 尽可能地使用 `Scaffold` 并为 content 布局设置对应的 `innerPaddings`值

* 使用 `Modifier.windowInsetsPadding`来进行适配

## IME

### 显示/隐藏键盘

```
val view = findViewById<ViewGroup>(android.R.id.content)

val insets = ViewCompat.getRootWindowInsets(view)
val imeVisible = windowInsets.isVisible(WindowInsetsCompat.Type.ime())
val imeHeight = windowInsets.getInsets(WindowInsetsCompat.Type.ime()).bottom

val controller = view.windowInsetsController

controller.show(WindowInsetsCompat.Type.ime())
controller.hide(WindowInsetsCompat.Type.ime())
```

### 沉浸式模式 (immersive mode)

```
controller.show(WindowInsetsCompat.Type.systemBars())
controller.hide(WindowInsetsCompat.Type.systemBars())
```

### 状态栏content着色（Status bar content color）

默认设置light 以及 dark 模式的系统栏（SDK 23+）
```
controller.isAppearanceLightStatusBars = true
controller.isAppearanceLightNavigationBars = true
```

### 给键盘加上动画

为了使键盘的开启/关闭和 app view 达到同步的效果，在inset变化时动态调整布局就显得尤为必要。

#### Xml based View
借助于 [WindowInsetsAnimationCompat.Callback](https://developer.android.com/reference/androidx/core/view/WindowInsetsAnimationCompat.Callback), 使得View能监测到 inset 动画。

```
fun onPrepare(animation: WindowInsetsAnimationCompat)

fun onStart(
    animation: WindowInsetsAnimationCompat,
    bounds: WindowInsetsAnimationCompat.BoundsCompat
):WindowInsetsAnimationCompat.BoundsCompat

fun onProgress(
    insets: WindowInsetsCompat,
    runningAnimations: (Mutable)List<WindowInsetsAnimationCompat!>
):WindowInsetsCompat

fun onEnd(animation: WindowInsetsAnimationCompat)
```

上述 callback 方法详细解析可以移步 [Animating your keyboard (part 2): reacting to WindowInset animations](https://medium.com/androiddevelopers/animating-your-keyboard-reacting-to-inset-animations-839be3d4c31b)

更多实现详情可以参考Sample 项目代码 [WindowInsetsAnimation](https://github.com/android/platform-samples/blob/main/samples/user-interface/window-insets/README.md)


#### Compose UI
Compose UI 中进一步封装了对于键盘联动的处理

[ChatScreen in Sample project 'socialite'](https://github.com/android/socialite/blob/main/app/src/main/java/com/google/android/samples/socialite/ui/chat/ChatScreen.kt#L195)



## Reference
* [WindowInsets — listeners to layouts](https://medium.com/androiddevelopers/windowinsets-listeners-to-layouts-8f9ccc8fa4d1)

* [Gesture Navigation: going edge-to-edge (I)](https://medium.com/androiddevelopers/gesture-navigation-going-edge-to-edge-812f62e4e83e)

* [Animating your keyboard(Part 2)](https://medium.com/androiddevelopers/animating-your-keyboard-reacting-to-inset-animations-839be3d4c31b)

* [socialite](https://github.com/android/socialite)
  
* [platform-samples](https://github.com/android/platform-samples)