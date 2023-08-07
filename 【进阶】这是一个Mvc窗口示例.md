## 1. 引用包
HeBianGu.Window.Link

## 2.修改App.cs 继承至ApplicationBase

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

            services.AddWindowDialog();

            services.AddMessageProxy();

            //  Do ：注册MVC服务
            services.AddMvc();

        }

        protected override void Configure(IApplicationBuilder app)
        {
            base.Configure(app);

            app.UseMainWindowSetting();

            //  Do：设置默认主题
            app.UseLocalTheme(l =>
            {
                l.AccentColor = (Color)ColorConverter.ConvertFromString("#FF003D99");

                l.DefaultFontSize = 14D;
                l.FontSize = FontSize.Small;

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
核心代码

注册服务

IMvcService

```C#
        protected override System.Windows.Window CreateMainWindow(StartupEventArgs e)
        {
            return new MainWindow();
        }

        protected override void ConfigureServices(IServiceCollection services)
        {
            base.ConfigureServices(services);

            //  Do ：注册Mvc服务
            services.AddMvc();
        }
```

## 3.修改App.xaml,继承至ApplicationBase,去掉StartupUri="MainWindow.xaml"

## 4.修改MainWindow 继承至h:LinkWindowBase
设置样式 Style="{DynamicResource {x:Static h:LinkWindowBase.DefaultKey}}"

Logo="/HeBianGu.General.WpfControlLib;component/Resources/logo.png"

## 5.MainWindow添加Links配置
```C#
<h:LinkWindowBase x:Class="HeBianGu.Demo.Demo30.MainWindow"
                  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                  xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
                  xmlns:h="https://github.com/HeBianGu"
                  xmlns:local="clr-namespace:HeBianGu.Demo.Demo30"
                  xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
                  Title=""
                  CaptionHeight="70"
                  Style="{DynamicResource {x:Static h:LinkWindowBase.DefaultKey}}"
                  mc:Ignorable="d">
    <h:LinkWindowBase.Links>
        <h:LinkAction Action="Home"
                      Controller="Home"
                      DisplayName="Home"
                      Logo="&#xe6a3;" />

        <h:LinkAction Action="Layout"
                      Controller="Layout"
                      DisplayName="Layout"
                      Logo="{x:Null}" />

        <h:LinkAction Action="Custom"
                      Controller="Custom"
                      DisplayName="Custom"
                      Logo="{x:Null}" />

        <h:LinkAction Action="Set"
                      Controller="Set"
                      DisplayName="Set"
                      Logo="{x:Null}" />
    </h:LinkWindowBase.Links>
</h:LinkWindowBase>

```

## 6.添加一个Layout页面
   添加View->Layout->HomeControl

   添加ViewModel->Layout->LayoutViewModel

   注意：Layout代表Controller的名称，Home代表Action页面

   添加View->Custom->HomeControl

   添加ViewModel->Custom->CustomViewModel

   添加View->Set->HomeControl

   添加ViewModel->>Set-->Set-ViewModel

## 7.添加ViewModel
   添加ViewModel->Layout->LayoutViewModel
```C#
    [ViewModel("Layout")]
    internal class LayoutViewModel : MvcViewModelBase
    {
    }
```

   添加ViewModel->Custom->CustomViewModel
```C#
    [ViewModel("Custom")]
    internal class >CustomViewModel: MvcViewModelBase
    {
    }
```

   添加ViewModel->Set->SetViewModel
```C#
    [ViewModel("Set")]
    internal class SetViewModel : MvcViewModelBase
    {
    }
```

   添加View->Custom->HomeControl

   添加ViewModel->Custom->CustomViewModel

   添加View->Set->HomeControl

   添加ViewModel->>Set-->Set-ViewModel

## 8.添加Controller
   添加Controller->LayoutController->Home
```C#
    [Controller("Layout")]
    internal class LayoutController : Controller<LayoutViewModel>
    {
        public async Task<IActionResult> Home()
        {
            return await this.ViewAsync();
        }
    }
```
   添加Controller->LayoutController->First

   添加Controller->LayoutController->Second

   添加Controller->CustomController->Home
```C#
   [Controller("Custom")]
    internal class CustomController : Controller<CustomViewModel>
    {
        public async Task<IActionResult> Home()
        {
            return await this.ViewAsync();
        }
    }
```
   添加Controller->SetController->Home
```C#
   [Controller("Set")]
    internal class SetController : Controller<SetViewModel>
    {
        public async Task<IActionResult> Home()
        {
            return await this.ViewAsync();
        }
    }
```

## 9.应用Controller控制页面跳转

```C#
        public async Task<IActionResult> Test()
        {  
            return await this.ViewAsync("First");
            return await this.ViewAsync("Second");
            return await this.Frist();
        }
```
## 10.示例地址HeBianGu.Demo.Demo30
[HeBianGu.Demo.Demo30](https://github.com/HeBianGu/WPF-ControlBase/tree/master/Source/Demo/HeBianGu.Demo.Demo30)