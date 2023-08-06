
## 1. Nuget 安装：HeBianGu.Window.Main

## 2. 修改MainWindow 继承至h:MainWindow

```C#  
<h:MainWindow x:Class="HeBianGu.Demo.Demo4.MainWindow"
              xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
              xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
              xmlns:h="https://github.com/HeBianGu"
              xmlns:local="clr-namespace:HeBianGu.Demo.Demo4"
              xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
              Title="这是一个最简单的MainWindow窗口示例"
              mc:Ignorable="d">
</h:MainWindow>
```
## 3. 修改App.cs 继承至ApplicationBase
```C# 
    public partial class App : ApplicationBase
    {
        protected override MainWindowBase CreateMainWindow(StartupEventArgs e)
        {
            return new MainWindow();
        }

        protected override void ConfigureServices(IServiceCollection services)
        {
            base.ConfigureServices(services);

            //  Do ：注册动画
            services.AddWindowAnimation();

            //  Do ：注册消息,如果不注册则使用弹窗
            services.AddMessageProxy();

        }

        protected override void Configure(IApplicationBuilder app)
        {
            base.Configure(app);

            //  Do：设置默认主题
            app.UseLocalTheme(l =>
            {
                l.AccentColor = (Color)ColorConverter.ConvertFromString("#FF0093FF");
                l.DefaultFontSize = 15D;
                l.FontSize = FontSize.Normal;

                l.ItemHeight = 36;
                l.RowHeight = 40;
                //l.ItemWidth = 120;
                l.ItemCornerRadius = 5;

                l.AnimalSpeed = 5000;
                l.AccentColorSelectType = 0;
                l.IsUseAnimal = false;

                l.ThemeType = ThemeType.Light;

                l.Language = Language.Chinese;

                l.AccentBrushType = AccentBrushType.LinearGradientBrush;
            });
        }

    }
```
## 4.修改App.xaml，继承至ApplicationBase，去掉StartupUri="MainWindow.xaml"
```C#  
<h:ApplicationBase x:Class="HeBianGu.Demo.Demo4.App"
                   xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                   xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                   xmlns:h="https://github.com/HeBianGu"
                   xmlns:local="clr-namespace:HeBianGu.Demo.Demo4">
</h:ApplicationBase>
```
## 5.启动程序可以看到主窗口变成MainWindow样式窗口