---
layout: post
title: 浅析ViewModel的误用
excerpt_separator:  <!--more-->
tags:
  - code
  - ViewModel
  - syntax highlighting
---

### 问题的出现

话说在适配Android 15 时，改变navigation bar的样式会引起 configuration change，正好测试 edge-to-edge的适配情况。我偶然发现样式切换后，app中的当前Activity 的`Fragments`都被重建了(recreated)。此时已选中的Fragment出现持续显示loading，而UI状态不再更新的问题。

### 调试的过程

首先想到的是 Web 端问题，因为`Fragment`重建后的初始动作只是重新加载`WebView`，随后根据JS event 对应改变UI的状态。在看到JS Bridge中的事件在本地log中显示已经收到后，我不禁想到应该把焦点转向App自身的实现逻辑了。

遗留的代码中`ViewModel`中通知处理 JS 事件是通过callback的方式来实现的，而此处的 `listener` 显得非常可疑 :

```kotlin
class XxxViewModel (private val listener: IxxListener) : ViewModel()
```

打印此时的 Fragment, ViewModel 和其关联的listener ：

首次加载:

```shell
Fragment: XxxFragment{64fbd97} (7766eabd-d631-48d5-a10d-e6fd801e263f tag=f3241)

XxxViewModel@3013c49, curr action Listener : XxxFragment{64fbd97} (7766eabd-d631-48d5-a10d-e6fd801e263f tag=f3241)
```

切换系统navigation bar后重新加载：
```shell
Fragment : XxxFragment{2cff441} (7766eabd-d631-48d5-a10d-e6fd801e263f tag=f3241)

XxxViewModel@3013c49, curr action Listener : XxxFragment{64fbd97} (e675060d-d030-4bd1-87cb-e98fcb3f4601)
```


### 根本原因

如 [前文](./2018-01-31-Android-Architecture-Component-解析之-ViewModel.md) 所述，ViewModel 实例的生命周期在配置变更后（configuration changes）仍然存在，并且保留了之前的状态。值得注意的是在 ViewModel 的创建过程中，再次调用 `ViewModelProvider`.get() 获取同类型的`ViewModel`时，它立即返回了之前缓存的实例。

```kotlin
public open operator fun <T : ViewModel> get(key: String, modelClass: Class<T>): T {
    val viewModel = store[key]
    if (modelClass.isInstance(viewModel)) {
        (factory as? OnRequeryFactory)?.onRequery(viewModel!!)
        return viewModel as T
    }
    // ...
}
```
该 `ViewModel` 实例，始终关联着的`listener`是最初由Factory初始化时传入的旧的`Fragment` 对象. 这也就解释了新UI上状态一直无法更新, 而 `ViewModel` 中的 log 却显示页面事件已经被触发的问题。 

