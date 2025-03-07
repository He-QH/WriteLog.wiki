`class Program
    {
        static async Task<int> test()
        {

            Console.WriteLine("start");
            await Task.Delay(10000);
            Console.WriteLine("fineshed");
            return 1;
        }
        static async Task test1()
        {
            int i = await test();
        }
        static  void Main(string[] args)
        {
         int i=   test().Result;
           
            Console.ReadKey();
            
        }
    }`
1. async 方法：返回一个 Task 或 Task<TResult> 对象，表示异步操作。
1. await 关键字：在调用异步方法时使用，暂停当前方法，直到异步操作完成。在此期间，当前线程可以执行其他任务。
`
class Program
    {
        static async Task<int> test()
        {
            Console.WriteLine("start");
            await Task.Delay(10000);
            Console.WriteLine("fineshed");
            return 1;
        }
        static async Task test1()
        {
            int i = await test();//异步执行test()，获取返回值
        }
        static  void Main(string[] args)
        {
         int i=   test().Result;//同步执行test()，获取返回值
            Console.ReadKey();
        }
    }
`