# Movement/Animation

***
## Changing objects height, width, margins, opacity to make it move



![moving rectangles](https://github.com/Thralldomm/Lessons/blob/main/recs.gif?raw=true)

```
//cs
 public partial class MainWindow : Window
    {
        
        public MainWindow()
        {
            InitializeComponent();

            Rect2_Move();
             
        }
        private void Grid_KeyDown(object sender, KeyEventArgs e)
        {
            if(Key.Space == e.Key)  
                Rect1_Jump();
         
        }

        public async void Rect2_Move() 
        {
            int i = -200;

            while (true)
            {
                await Task.Delay(20);
                Rect2.Margin = new Thickness(0,  0, i += 20, 10);
                if (i >= 800)
                {
                    Rect2.Margin = new Thickness(0, 0, -200, 10);
                    i = -200;
                }
            }
             

        }

        public async void  Rect1_Jump( )
        {
            int i = 30;

           while(i< 200)
            {
                await Task.Delay(30);
                Rect.Margin = new Thickness(5, 0, 200, i+=10);
            }
            while (i > 30)
            {
                await Task.Delay(30);
                Rect.Margin = new Thickness(5, 0, 200, i-=10);
            }

        }

     
    }

```


```
<!-- xaml -->
<Window  ...
        KeyDown="Grid_KeyDown"
        >
    <Grid > 
        <Rectangle Width="200"
                   Height="200"
                   Fill="Aqua"
                   Opacity="200"
                   Margin="5, 0, 200, 30"
                   VerticalAlignment="Bottom"
                   Name="Rect"/>

        <Rectangle Width="150"
                   Name="Rect2"
                   Height="90"
                   Fill="Black"
                   VerticalAlignment="Bottom"
                   HorizontalAlignment="Right"
                   Margin="0, 0, -200, 10"/>
         
    </Grid>
</Window>

```
*** 

## TypeAnimation


* ByteAnimation

* ColorAnimation

* DecimalAnimation

* DoubleAnimation

* Int16Animation

* Int32Animation

* Int64Animation

* PointAnimation

* Point3DAnimation

* QuarternionAnimation

* RectAnimation

* Rotation3DAnimation

* SingleAnimation

* SizeAnimation

* ThicknessAnimation

* VectorAnimation

* Vector3DAnimation

*** 

### Double Animation + Storyboard

![blinking circle](https://github.com/Thralldomm/Lessons/blob/main/circle.gif?raw=true)



Just CS:
```
// cs
public void Animation(int length, double repetition)
        { 
            DoubleAnimation animation = new DoubleAnimation
            {
                From = 1.0,
                To = 0.0,
                //AutoReverse = true, 
                Duration = new Duration(TimeSpan.FromMilliseconds(length)),
                RepeatBehavior = RepeatBehavior.Forever 
            };
            Storyboard storyboard = new Storyboard();
            storyboard.Children.Add(animation);
            Storyboard.SetTarget(animation, Circle);
            Storyboard.SetTargetProperty(animation, new PropertyPath("Opacity"));
            storyboard.Begin();

        }
        private void Grid_KeyDown(object sender, KeyEventArgs e)
        { 
            Animation(600, 6.0); 
        }
```
 
```
<!-- xaml for a circle -->
<Rectangle Width="300"
                   Height="300" 
                   Fill="Coral" 
                   RadiusX="150"
                   RadiusY="150"
                  Name="Circle"
                   />
```


Just XAML:

```
 <Rectangle
                Name="MyRectangle"
                Width="100" 
                Height="100"
                Fill="Blue">
            <Rectangle.Triggers>
                <!-- Animates the rectangle's opacity. -->
                <EventTrigger RoutedEvent="Rectangle.Loaded">
                    <BeginStoryboard>
                        <Storyboard>
                            <DoubleAnimation
                                    Storyboard.TargetName="MyRectangle" 
                                    Storyboard.TargetProperty="Opacity"
                                    From="1.0" To="0.0" Duration="0:0:5" 
                                    AutoReverse="True" RepeatBehavior="Forever"/>
                        </Storyboard>
                    </BeginStoryboard>
                </EventTrigger>
            </Rectangle.Triggers>
        </Rectangle>


```

***
 
### ColorAnimation

Выполняет анимацию значения свойства [Color] между двумя целевыми значениями с помощью линейной интерполяции в течение указанного времени [Duration] 

![ColorAnimation rectangle](https://github.com/Thralldomm/Lessons/blob/main/color_anim.gif?raw=true)


```
 <Rectangle
                Name="MyRectangle"
                Width="100" 
                Height="100"
            Fill="Blue"
                >
            <Rectangle.Triggers>
                <!-- Animates the rectangle's color(fill). -->
                <EventTrigger RoutedEvent="Rectangle.MouseLeftButtonDown">
                    <BeginStoryboard>
                        <Storyboard>
                            <ColorAnimation
                                    Storyboard.TargetName="MyRectangle" 
                                   Storyboard.TargetProperty="(Rectangle.Fill).(SolidColorBrush.Color)" 
                                    FillBehavior="Stop" 
                                To="Pink"
                                AutoReverse="True"
                                    Duration="0:0:2"/>
                        </Storyboard>
                    </BeginStoryboard>
                </EventTrigger>
            </Rectangle.Triggers>
        </Rectangle>
```


***

### ThicknessAnimation (Margin)

![ThicknessAnimation rectangle](https://github.com/Thralldomm/Lessons/blob/main/thick_anim.gif?raw=true)


```
<Rectangle
                Name="MyRectangle"
                Width="100" 
                Height="100"
            Margin="0 100 200 0"
            Fill="Blue"
                >
            <Rectangle.Triggers>
                <!-- Animates the rectangle's color(fill). -->
                <EventTrigger RoutedEvent="Rectangle.MouseLeftButtonDown">
                    <BeginStoryboard>
                        <Storyboard>
                            <ThicknessAnimation
                                    Storyboard.TargetName="MyRectangle" 
                                   Storyboard.TargetProperty="(Rectangle.Margin)" 
                                    To="300 100 200 0" 
                                AutoReverse="True"
                                    Duration="0:0:2"/>
                        </Storyboard>
                    </BeginStoryboard>
                </EventTrigger>
            </Rectangle.Triggers>
        </Rectangle>
```

***

## TypeAnimationUsingKeyFrames

Aнимации по ключевым кадрам или фреймам


* BooleanAnimationUsingKeyFrames

* ByteAnimationUsingKeyFrames

* CharAnimationUsingKeyFrames

* ColorAnimationUsingKeyFrames

* DecimalAnimationUsingKeyFrames

* DoubleAnimationUsingKeyFrames

* Int16AnimationUsingKeyFrames

* Int32AnimationUsingKeyFrames

* Int64AnimationUsingKeyFrames

* MatrixAnimationUsingKeyFrames

* ObjectAnimationUsingKeyFrames

* PointAnimationUsingKeyFrames

* Point3DAnimationUsingKeyFrames

* QuarternionAnimationUsingKeyFrames

* RectAnimationUsingKeyFrames

* Rotation3DAnimationUsingKeyFrames

* SingleAnimationUsingKeyFrames

* SizeAnimationUsingKeyFrames

* StringAnimationUsingKeyFrames

* ThicknessAnimationUsingKeyFrames

* VectorAnimationUsingKeyFrames

* Vector3DAnimationUsingKeyFrames

***

### DoubleAnimationUsingKeyFrames

![floating square using Key Frames](https://github.com/Thralldomm/Lessons/blob/main/keyframe_square.gif?raw=true)


```
<!-- xaml -->
 <Border Width="400" BorderBrush="Black">

            <Rectangle Fill="Blue" 
      Width="50" Height="50"
      HorizontalAlignment="Left">
                <Rectangle.RenderTransform>
                    <TranslateTransform 
          x:Name="MyAnimatedTranslateTransform" 
          X="0" Y="0" />
                </Rectangle.RenderTransform>
                <Rectangle.Triggers>
                    <EventTrigger RoutedEvent="Rectangle.MouseLeftButtonDown">
                        <BeginStoryboard>
                            <Storyboard>

                                <!-- Animate the TranslateTransform's X property
                   from 0 to 350, then 50,
                   then 200 over 10 seconds. -->

                                <DoubleAnimationUsingKeyFrames
                Storyboard.TargetName="MyAnimatedTranslateTransform"
                Storyboard.TargetProperty="X"
                Duration="0:0:10">
                                    <LinearDoubleKeyFrame Value="0" KeyTime="0:0:0" />
                                    <LinearDoubleKeyFrame Value="190" KeyTime="0:0:2:50" />
                                    <LinearDoubleKeyFrame Value="350" KeyTime="0:0:5" />
                                    <LinearDoubleKeyFrame Value="190" KeyTime="0:0:7:50" />
                                    <LinearDoubleKeyFrame Value="0" KeyTime="0:0:10" />
                                </DoubleAnimationUsingKeyFrames>

                                <DoubleAnimationUsingKeyFrames
                Storyboard.TargetName="MyAnimatedTranslateTransform"
                Storyboard.TargetProperty="Y"
                Duration="0:0:10">
                                    <LinearDoubleKeyFrame Value="0" KeyTime="0:0:0" />
                                    <LinearDoubleKeyFrame Value="-75" KeyTime="0:0:1" />
                                    <LinearDoubleKeyFrame Value="-130" KeyTime="0:0:2" />
                                    <LinearDoubleKeyFrame Value="-150" KeyTime="0:0:2:50" />
                                    <LinearDoubleKeyFrame Value="-130" KeyTime="0:0:3" />
                                    <LinearDoubleKeyFrame Value="-75" KeyTime="0:0:4" />
                                    <LinearDoubleKeyFrame Value="0" KeyTime="0:0:5" />

                                    <LinearDoubleKeyFrame Value="75" KeyTime="0:0:6" />
                                    <LinearDoubleKeyFrame Value="130" KeyTime="0:0:7" />
                                    <LinearDoubleKeyFrame Value="150" KeyTime="0:0:7:50" />
                                    <LinearDoubleKeyFrame Value="130" KeyTime="0:0:8" />
                                    <LinearDoubleKeyFrame Value="75" KeyTime="0:0:9" />
                                    <LinearDoubleKeyFrame Value="0" KeyTime="0:0:10" />
 
                                </DoubleAnimationUsingKeyFrames>
                            </Storyboard>
                        </BeginStoryboard>
                    </EventTrigger>
                </Rectangle.Triggers>
            </Rectangle>
        </Border>

```

***
 
## TypeAnimationUsingPath

Классы, которые используют для анимации объект PathGeometry

* DoubleAnimationUsingPath

* MatrixAnimationUsingPath

* PointAnimationUsingPath


***

### PathGeometry


#### CS:
