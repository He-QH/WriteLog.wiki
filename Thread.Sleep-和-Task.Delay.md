1. Task.Delay(1000):
启动一个异步任务：Task.Delay(1000) 会启动一个新的异步任务，该任务将在 1 秒钟后完成。
立即继续执行后续代码：由于没有使用 await 关键字，当前线程会立即继续执行后续代码，而不会等待 1 秒钟过去。

1. await Task.Delay(1000):
等待一个任务完成：await Task.Delay(1000) 会等待 Task.Delay(1000) 返回的任务完成。
释放当前线程：在等待期间，当前线程会被释放，可以继续执行其他任务(不能执行后续代码，可以去更新UI等)。一旦任务完成，await 表达式会恢复执行，继续执行后续代码。

1. Thread.Sleep(1000):
阻塞当前线程：Thread.Sleep(1000) 会阻塞当前线程 1 秒钟，期间线程无法执行任何其他任务。

1. await Task.Delay(1000);   await 释放当前线程，然后.NET启动1 秒钟的计时器，时间结束后，.NET从线程池调用一个线程来执行后续任务

``` 
Console.WriteLine("开始");
        Thread.Sleep(1000); // 阻塞当前线程1秒钟
        Console.WriteLine("结束");
```

```
 Console.WriteLine("开始");
        await Task.Delay(1000); // 异步等待1秒钟，不阻塞当前线程
        Console.WriteLine("结束");
```

```
 Console.WriteLine("开始");
        Task.Delay(1000); // 不会等待1秒钟，只是启动一个任务
        Console.WriteLine("结束");
```
```
Task.Run(() => 
{ 
    Console.WriteLine("开始");
    await Task.Delay(1000); // 等待1秒钟，释放当前线程
    Console.WriteLine("结束"); 
});
```
