标记 async 的方法：
允许使用 await 关键字来异步执行代码。
编译器会将方法转换为状态机，以支持异步操作。
通常用于执行异步任务，如网络请求或文件操作。

无标记 async 但返回 Task 的方法：
返回 Task 表示该方法可能是异步的，但没有显式地使用 async 关键字。
这种方法可能不会正确处理异步操作，因为编译器不会生成状态机。
通常用于包装异步操作，但需要确保内部逻辑正确处理异步任务。

1. async 方法：返回一个 Task 或 Task<TResult> 对象，表示异步操作。
1. await 关键字：在调用异步方法时使用，暂停当前方法，直到异步操作完成。在此期间，当前线程可以执行其他任务。
```
 class Program
    {
        static async Task<int> test()
        {
            Console.WriteLine("开始");
            await Task.Delay(10000);//异步延迟10秒
            Console.WriteLine("结束");
            return 1;
        }
        static async Task test1()
        {
            //await释放主线程，从线程池中调用线程执行test()
            int i = await test();//异步执行test()，获取返回值
            //test()执行完成后，主线程开始执行 "开始"
            Console.WriteLine("开始");
        }
        static void Main(string[] args)
        {
            //会阻塞主线程
            int i = test().Result;//同步执行test()，获取返回值
            Console.ReadKey();
        }
    }
```
```
  await TestAsync();
  async Task TestAsync()
  {
     await Task.Run(() =>
      {
          for (int i = 0; i < 1000; i++)
          {
              Console.WriteLine(i);
          }
      });
    
  }
```