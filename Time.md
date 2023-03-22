# Timer


##### 

Первым делом создается объект делегата TimerCallback, который в качестве параметра принимает метод. Причем данный метод должен в качестве параметра принимать объект типа object.

И затем создается таймер. Данная перегрузка конструктора таймера принимает четыре параметра:

* объект делегата TimerCallback

* объект, передаваемый в качестве параметра в метод Count

* количество миллисекунд, через которое таймер будет запускаться. В данном случае таймер будет запускать немедленно после создания, так как в качестве значения используется 0

* интервал между вызовами метода Count

И, таким образом, после запуска программы каждые две секунды будет срабатывать метод Count.

Если бы нам не надо было бы использовать параметр obj у метода Count, то при создании таймера мы могли бы указывать в качестве соответствующего параметра значение null: Timer timer = new Timer(tm, null, 0, 2000);





```
    class Program
    {
        static void Main(string[] args)

    {

        int num = 0; 

        TimerCallback tm = new TimerCallback(Count);

        Timer timer = new Timer(tm, num, 0, 2000);

        Console.ReadLine();

    }

    public static void Count(object obj)

    {

        int x = (int)obj;

        for (int i = 1; i < 9; i++, x++)

        {

            Console.WriteLine($"{x * i}");      

        }

    }

    }
```



***


# Async/await

  The function needs to be ASYNC, so that AWAIT task works in it meaning its not waiting for other function to finish, they will be working simultaneously (not really, if a computer has one kernel it would SEEM that they are running simultaneously, in reality they are working one after each other standing in a queue with a little delay)



    public MainWindow()
        {
            InitializeComponent();
            CountAsync(null);
            CountAsync2(null);
            Console.ReadLine();

        }

        public async Task CountAsync(object obj) 
        {
            while(true)
            {
                await Task.Delay(2000);
                Texty.Text += "1 ";
            }

        }

        public async Task CountAsync2(object obj)
        {
            while (true)
            {
                await Task.Delay(2000);
                Texty2.Text += "1 ";
            }

        }