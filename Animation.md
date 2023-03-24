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


* `From`: начальное значение, с которого будет начинается анимация

* `To`: конечное значение

* `Duration`: время анимации в виде объекта TimeSpan

* `By`: значение, которое указывает, насколько должно увеличиться анимируемое свойство. Свойство By используется вместо свойства To

* `RepeatBehavior`: позволяет установить, как анимация будет повторяться

* `AccelerationRatio`: задает ускорение анимации

* `DecelerationRatio`: устанавливает замедление анимации

* `SpeedRatio`: устанавливает скорость анимации. По умолчанию значение 1.0

* `AutoReverse`: при значении true анимация выполняется в противоположную сторону

* `FillBehavior`: определеяет поведение после окночания анимации. Если оно имеет значение Stop, то после окончания анимации объект возвращает прежние значения: buttonAnimation.FillBehavior = FillBehavior.Stop. Если же оно имеет значение HoldEnd, то анимация присваивает анимируемому свойству новое значение.

* Complited - обработчик события, при завершении анимации 




Одна анимация может работать только с одним свойством. Чтобы анимировать 2+ свойства, для каждого нужно создать отдельную анимацию


![blinking circle](https://github.com/Thralldomm/Lessons/blob/main/circle.gif?raw=true)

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



![jumping circle using Key Frames](https://github.com/Thralldomm/Lessons/blob/main/keyf.gif?raw=true)



Также можно указать:  KeyTime="66%"




```
 <Canvas Background="Black">
        <Ellipse Width="20" Height="20" Canvas.Bottom="0" Canvas.Left="120">
            <Ellipse.Fill>
                <RadialGradientBrush RadiusX="1" RadiusY="1" GradientOrigin="0.3, 0.3">
                    <GradientStop Color="White" Offset="0" />
                    <GradientStop Color="Black" Offset="1" />
                </RadialGradientBrush>
            </Ellipse.Fill>
            <Ellipse.Triggers>
                <EventTrigger RoutedEvent="Window.Loaded">
                    <BeginStoryboard>
                        <Storyboard>
                            <DoubleAnimationUsingKeyFrames
                                Storyboard.TargetProperty="(Canvas.Bottom)"
                                Duration="0:0:3" AutoReverse="True"
                                RepeatBehavior="Forever" DecelerationRatio="1" >
                                <LinearDoubleKeyFrame KeyTime="0%" Value="0" />
                                <LinearDoubleKeyFrame KeyTime="33%" Value="60" />
                                <LinearDoubleKeyFrame KeyTime="66%" Value="120" />
                                <LinearDoubleKeyFrame KeyTime="99%" Value="180" />
                            </DoubleAnimationUsingKeyFrames>

                            <ColorAnimationUsingKeyFrames
                                Storyboard.TargetProperty="Fill.GradientStops[1].Color"
                                Duration="0:0:3" RepeatBehavior="Forever" AutoReverse="True">

                                <ColorAnimationUsingKeyFrames.KeyFrames>
                                    <LinearColorKeyFrame KeyTime="0:0:1" Value="Green" />
                                    <LinearColorKeyFrame KeyTime="0:0:2" Value="Red" />
                                </ColorAnimationUsingKeyFrames.KeyFrames>
                            </ColorAnimationUsingKeyFrames>
                        </Storyboard>
                    </BeginStoryboard>
                </EventTrigger>
            </Ellipse.Triggers>
        </Ellipse>
    </Canvas>

```


Кроме линейных есть еще несколько видов кадров анимации:

* Дискретные кадры, например, `DiscreteColorKeyFrame`, они обеспечивают резкую смену кадров.


```
<ColorAnimationUsingKeyFrames.KeyFrames>
                                    <DiscreteColorKeyFrame KeyTime="0:0:1" Value="Green" />
                                    <DiscreteColorKeyFrame KeyTime="0:0:2" Value="Red" />
                                </ColorAnimationUsingKeyFrames.KeyFrames>
```


* Кадры, на основе сплайнов, например, `SplineDoubleKeyFrame`. В этом случае анимация строиться на основе кривой Безье. Свойство KeySpline определяет начальную и конечную точки участка сплайна. При чем начальная точка сплайна находится в начале координат (0,0), а конечная - в конце (1,1). Получаемый сплайн является отношением между временем (координата X) и анимируемым значением (координата Y).

```
<DoubleAnimationUsingKeyFrames
        Storyboard.TargetProperty="(Canvas.Bottom)"
        Duration="0:0:3" AutoReverse="True"
        RepeatBehavior="Forever" DecelerationRatio="1" >
    <SplineDoubleKeyFrame KeySpline="0,1 1,0" KeyTime="0%" Value="0" />
    <SplineDoubleKeyFrame KeySpline="0,1 1,0" KeyTime="33%" Value="60" />
    <SplineDoubleKeyFrame KeySpline="0,1 1,0" KeyTime="66%" Value="120" />
    <SplineDoubleKeyFrame KeySpline="0,1 1,0" KeyTime="100%" Value="180" />
</DoubleAnimationUsingKeyFrames>
```

***
 
## TypeAnimationUsingPath

Классы, которые используют для анимации объект PathGeometry

* DoubleAnimationUsingPath

* MatrixAnimationUsingPath

* PointAnimationUsingPath


***

### PathGeometry

PathGeometry позволяет создавать более сложные по характеру геометрии. PathGeometry содержит один или несколько компонентов PathFigure. Объект PathFigure в свою очередь формируется из PathSegment и бывают нескольких видов:

* LineSegment задает отрезок прямой линии между двумя точками

* ArcSegment задает дугу

* BezierSegment задает кривую Безье

* QuadraticBezierSegment задает квадратичную кривую Безье

* PolyLineSegment задает сегмент из нескольких линий

* PolyBezierSegment задает сегмент из нескольких кривых Безье

* PolyQuadraticBezierSegment задает сегмент из нескольких квадратичных кривых Безье



Свойства PathFigure:

* StartPoint - точка начала первой фигуры

* IsClosed - если значение равно true, то первая и последняя точки (если они не совпадают) соединяются

* IsFilled - если значение равно true, то площадь внутри пути окрашивается кистью, заданной свойством Fill у объекта Path

***

#### LineSegment


![LineSegment triangle](https://github.com/Thralldomm/Lessons/blob/main/line.png?raw=true)

```
<Path Fill="LightPink" Stroke="Blue">
        <Path.Data>
            <PathGeometry>
                <PathFigure IsClosed="True" StartPoint="10,100">
                    <LineSegment Point="100,100" />
                    <LineSegment Point="100,50" />
                </PathFigure>
            </PathGeometry>
        </Path.Data>
    </Path>
```
***

#### ArcSegment

![ArcSegment arc](https://github.com/Thralldomm/Lessons/blob/main/arc.png?raw=true)

```
  <Path Stroke="DarkOliveGreen" Fill="Red">
            <Path.Data>
                <PathGeometry>
                    <PathFigure IsClosed="True" StartPoint="50,100">
                        <ArcSegment Point="450,150" Size="200,200" />
                    </PathFigure>
                </PathGeometry>
            </Path.Data>
        </Path>
```

* Начальная точка - Start Point (PathFigure)
* Конечная точка - Point (ArcSegment)
* Размер окружностей, по которым строится дуга - Size (ArcSegment) 

***

#### BezierSegment

Кривые Безье представляют линии, для построения которых применяются сложные математические преобразования

![BezierSegment bez](https://github.com/Thralldomm/Lessons/blob/main/bez.png?raw=true)

```
   <Path Stroke="Blue">
            <Path.Data>
                <PathGeometry>
                    <PathFigure StartPoint="100,100">
                        <BezierSegment Point1="100,200" Point2="200,10" Point3="300,300" />
                    </PathFigure>
                </PathGeometry>
            </Path.Data>
        </Path>
```

* Начальная точка - StartPoint (PathFigure)
* Для простой кривой Безье:
   - Point1, Point2 - промежуточные точки
   - Point3 - конечная точка
* Для квадратичной кривой:
   - Point2 - конечная точка
   - Point1 - промежуточная.
***


#### Сокращенная запись пути

![Short](https://github.com/Thralldomm/Lessons/blob/main/sokr.png?raw=true)

```
<Path Stroke="Red">
    <Path.Data>
        <PathGeometry>
            <PathFigure StartPoint="20,170">
                <LineSegment Point="50,170" />
            </PathFigure>
        </PathGeometry>
    </Path.Data>
</Path>
```

или 

```
<Path Stroke="Red">
    <Path.Data>
        <PathGeometry Figures="M 20,170 L 50,170 Z" />
    </Path.Data>
</Path>
```

или

```
<Path Data="M 20,170 L 50,170 Z" Stroke="Red" />
```


`M x,y` - Создает новый объект PathFigure и указывает на его начальную точку

`Z` - Завершает фигуру и устанавливает свойство IsClosed в true. Если же не требуется завершать фигуру, то вместо Z употребляется буква M

`L x,y` - Создает объект LineSegment до указанной точки

`A raduisX, radiusY, degrees, isLargArc, IaClockwize, x,y` - Создает новый объект ArcSegment с соответствующими параметрами

`С x1,y1,x2,y2,x,y` - Создает новый объект BezierSegment по указанным точкам

`Q x1,y1, x,y` - Создает новый объект QuadraticBezierSegment по указанным точкам

`S x1,y1, x,y` - Создает новый объект BezierSegment по указанным точкам


***

#### CS:

![koordinat cs](https://github.com/Thralldomm/Lessons/blob/main/cs.png?raw=true)

```
public MainWindow()
        {
            InitializeComponent();

            PathGeometry pathGeom = new PathGeometry();
            Path p = new Path();

            LineSegment vertLS = new LineSegment();
            PathFigure vertPF = new PathFigure
            {
                StartPoint = new Point(10, 150)
            };
            vertLS.Point = new Point(10, 10);
            vertPF.Segments.Add(vertLS);
            pathGeom.Figures.Add(vertPF);

            LineSegment horLS = new LineSegment();
            PathFigure horPF = new PathFigure
            {
                StartPoint = new Point(10, 150)
            };
            horLS.Point = new Point(150, 150);
            horPF.Segments.Add(horLS);
            pathGeom.Figures.Add(horPF);

            for (byte i = 2; i < 14; i++)
            {
                PathFigure pf = new PathFigure();
                pf.StartPoint = new Point(i * 10, 155);
                LineSegment a = new LineSegment();
                a.Point = new Point(i * 10, 145);
                pf.Segments.Add(a);
                pathGeom.Figures.Add(pf);
            }

            for (byte i = 3; i < 15; i++)
            {
                PathFigure pf = new PathFigure();
                pf.StartPoint = new Point(5, i * 10);
                LineSegment a = new LineSegment();
                a.Point = new Point(15, i * 10);
                pf.Segments.Add(a);
                pathGeom.Figures.Add(pf);
            }

            PolyLineSegment vertArr = new PolyLineSegment();
            vertArr.Points = new PointCollection
            {
                new Point(10, 10),
                new Point(15, 15)
            };
            PathFigure vertArrF = new PathFigure();
            vertArrF.StartPoint = new Point(5, 15);
            vertArrF.Segments.Add(vertArr);
            pathGeom.Figures.Add(vertArrF);

            PolyLineSegment horArr = new PolyLineSegment();
            horArr.Points = new PointCollection
            {
                new Point(150, 150),
                new Point(145, 155)
            };
            PathFigure horArrF = new PathFigure();
            horArrF.StartPoint = new Point(145, 145);
            horArrF.Segments.Add(horArr);
            pathGeom.Figures.Add(horArrF);

            p.Data = pathGeom;
            p.Stroke = Brushes.Black;

            grid1.Children.Add(p);
        }
```
***

## DoubleAnimationUsingPath

![DoubleAnimationUsingPath](https://github.com/Thralldomm/Lessons/blob/main/path.png?raw=true)

 
Каждый объект анимации с помощью свойства PathGeometry устанавливает ссылку на объект PathGeometry, а свойство Source получает или задает аспект объекта анимации PathGeometry, определяющий ее выходное значение.


```
 <Window.Resources>
        <PathGeometry x:Key="geometryPath">
            <PathFigure IsClosed="True" StartPoint="10, 10">
                <PolyLineSegment Points="220,10 220,175 10,175" />
            </PathFigure>
        </PathGeometry>
    </Window.Resources>
    <Canvas Background="Black">
        <Path Stroke="Red" Data="{StaticResource geometryPath}" Canvas.Top="10" Canvas.Left="10" />
        <Ellipse Width="15" Height="15" Canvas.Top="177" Canvas.Left="120">
            <Ellipse.Fill>
                <RadialGradientBrush RadiusX="1" RadiusY="1" GradientOrigin="0.3, 0.3">
                    <GradientStop Color="White" Offset="0" />
                    <GradientStop Color="Black" Offset="1" />
                </RadialGradientBrush>
            </Ellipse.Fill>
            <Ellipse.Triggers>
                <EventTrigger RoutedEvent="Window.Loaded">
                    <BeginStoryboard>
                        <Storyboard>
                            <DoubleAnimationUsingPath Storyboard.TargetProperty="(Canvas.Top)"
  Duration="0:0:5" RepeatBehavior="Forever"
  PathGeometry="{StaticResource geometryPath}" Source="Y" >
                            </DoubleAnimationUsingPath>
                            <DoubleAnimationUsingPath Storyboard.TargetProperty="(Canvas.Left)"
  Duration="0:0:5" RepeatBehavior="Forever"
  PathGeometry="{StaticResource geometryPath}" Source="X" >
                            </DoubleAnimationUsingPath>
                        </Storyboard>
                    </BeginStoryboard>
                </EventTrigger>
            </Ellipse.Triggers>
        </Ellipse>
    </Canvas>
```
***



## Плавность анимации 
    
Для создания плавности анимации используется различные функции плавности или эластичности (Easing functions). Их основная задача - сделать ход анимации более плавным, более естественным.

Рассмотрим самую простейшую функцию анимации - `ElasticEase`. С помощью ее свойства `Oscillations` можно определить количество колебательных движений во время анимации, в итоге анимируемый элемент как бы пружинится.

Свойство `Springiness` позволяет установить жесткость, и чем больше это значение, тем быстрее затухают колебания.

Еще одно свойство EasingMode указывает на режим эластичности и может принимать одно из трех значений:

`EaseIn`: функция плавности применяется в начале анимации

`EaseOut`: функция плавности применяется в конце анимации

`EaseInOut`: функция плавности применяется в начале и в конце анимации

 
 ```
<Button Width="70" Height="25" Content="Кнопка">
    <Button.Triggers>
        <EventTrigger RoutedEvent="Loaded">
            <EventTrigger.Actions>
                <BeginStoryboard>
                    <Storyboard>
                        <DoubleAnimation Storyboard.TargetProperty="Width"
   To="150"
   Duration="0:0:5">
 
                            <DoubleAnimation.EasingFunction>
                                <ElasticEase EasingMode="EaseOut" Oscillations="5" Springiness="4" />
                            </DoubleAnimation.EasingFunction>
 
                        </DoubleAnimation>
                    </Storyboard>
                </BeginStoryboard>
            </EventTrigger.Actions>
        </EventTrigger>
    </Button.Triggers>
</Button>
```


 * Oscillations="5" - указывает, что будет пять колебаний. А свойсто 
 * EasingMode="EaseOut" -  устанавливает, что эти колебания будут в конце анимации. Если бы мы захотели увидить колебания в начале, то соответственно надо было бы использовать настройку EasingMode="EaseIn"



В WPF определено всего 11 функций плавности анимации:


* BackEase возвращает анимацию назад, а ее свойство Amplitute задает амплитуду возврата

* BounceEase создает эффект отскока, а свойство Bounces устанавливает количество отскоков.

* ElasticEase создает анимацию осцилляций пружины назад и вперед до момента ее полной остановки

* SineEase создает анимацию с помощью формулы синуса

* ExponentialEase создает анимацию с помощью экспоненциальной формулы.

* CircleEase создает анимацию с помощью цикличной функции.

* QuadraticEase функция плавности на основе квадратичной функции f(t) = t2

* CubicEase функция плавности на основе кубической функции f(t) = t3

* QuarticEase создает анимацию с помощью формулы f(t) = t4

* QuinticEase создает анимацию с помощью формулы f(t) = t5

* PowerEase ускоряет анимацию вначале и замедляет в конце, используя функцию f(t) = tp. В зависимости от значения экспоненты p посредством этой функции мы можем замещать функции QuadraticEase, QuarticEase и QuinticEase

Например, применение функции PowerEase:

 ```
<DoubleAnimation.EasingFunction>
    <PowerEase Power="6" />
</DoubleAnimation.EasingFunction>
```

Или функция BounceEase:

```
<DoubleAnimation.EasingFunction>
    <BounceEase EasingMode="EaseOut" Bounces="3" />
</DoubleAnimation.EasingFunction>
```


#### Создание своей функции анимации

WPF имеет ограниченный набор функций плавности, и, возможно, в какой-то момент их станет недостаточно. В этом случае можно созать свою функцию. К счастью, определение функции плавности представляет довольно тривиальный процесс.

Например, определим функцию, которая использует для выисления значений функцию f(t) = t6. Для этого добавим в проект следующий класс:

 ```
public class SexticEase : EasingFunctionBase
{
    protected override double EaseInCore(double normalizedTime)
    {
        return normalizedTime * normalizedTime * normalizedTime
                 * normalizedTime * normalizedTime * normalizedTime;
    }
 
         
    protected override Freezable CreateInstanceCore()
    {
        return new SexticEase();
    }
}
```
Метод EaseInCore() выполняет всю работу функции плавности. Он получает текущее значение анимируемого свойства в виде параметра normalizedTime. Здесь мы просто возводит его в шестую степень. А метод CreateInstanceCore() должен возвращать объект функции анимации.

Применение функции в XAML:

```
<DoubleAnimation Storyboard.TargetProperty="Width"
                To="150"
                Duration="0:0:5">
 
    <DoubleAnimation.EasingFunction>
        <local:SexticEase EasingMode="EaseOut" />
    </DoubleAnimation.EasingFunction>
</DoubleAnimation>
```