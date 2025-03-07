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