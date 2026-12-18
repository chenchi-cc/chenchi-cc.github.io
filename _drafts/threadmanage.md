---
layout: post
title: Windows 下的线程管理浅谈
categories: Windows
description: Windows 下优雅的线程管理技术探讨。
keywords: 线程
---

在 Windows 下创建一个线程执行异步任务时，可以先看一个最简单的例子。

```
CreateThread(NULL, 0, ThreadFunc, pParam, 0, NULL);
```

《Windows 核心编程》的线程章节介绍了链接 CRT 的 C/C++ 程序如何使用 `_beginthreadex` 创建线程。

```
_beginthreadex(NULL, 0, ThreadFunc, 0, NULL);
```

MSDN 对 `CreateThread` 的说明里有两句值得注意。

> When a thread terminates, the thread object attains a signaled state, satisfying any threads that were waiting on the object.
>
> The thread object remains in the system until the thread has terminated and all handles to it have been closed through a call to CloseHandle.

所以在不需要的时候，还是忙不迭地把线程句柄关掉吧！不然线程对象会一直逗留在进程里不回收。于是代码又变成了这样：

```
HANDLE hThread = (HANDLE)_beginthreadex(NULL, 0, ThreadFunc, 0, NULL);

...

CloseHandle(hThread);
```

但是其实回头看一下，到这个地步为止，线程都是处于不受管控的状态，就像大家口中的「野指针」一样，是「野线程」。
