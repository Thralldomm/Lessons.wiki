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