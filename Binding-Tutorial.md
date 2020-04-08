# Binding in Xamarin

This document contains tutorial topics about binding in Xamarin.

[1- Xaml binding to properties of a control in the same page (Intra-Binding)](#1-intra-binding)

[2- Binding to a property of the same class in code behind](#2-bind-to-property-of-code-behind)

[3- Create a control with custom bindable property](#3-bindable-property)

[4- Binding to a converter](#4-converters)

## 1-Intra-Binding

### 1-1- A simple binding
```xaml
<Label 
    Text="{Binding
    Source={x:Reference Slider},
    Path=Value, StringFormat='Value is: {0:F2}'}"
    />
<Slider x:Name="Slider"/>
```
### 1-2- Binding multiple properties of a single control to the properties of another control
```xaml
<Label 
    BindingContext="{x:Reference slider}"
    Text="{Binding Value,
    StringFormat='Value is: {0:F2}'}"
    Opacity="{Binding Value}"
    />
<Slider x:Name="slider"/>
```
### 1-3- Multiple controls bind to a common control
binding context of the parent control that surrounds all guest controls should be set to the host control
```xaml
<StackLayout
    BindingContext="{x:Reference slider}">
    <BoxView 
        BackgroundColor="Green"
        Opacity="{Binding Value}"
        />
    <Label 
        Text="{Binding Value,
        StringFormat='Value is: {0:F2}'}"
        Opacity="{Binding Value}"
        />
    <Slider
        WidthRequest="100" 
        Value="0.5"
        x:Name="slider"/>
</StackLayout>
```
## 2-Bind to property of code behind
XAML code:
```xaml
...
<Label Text="{Binding Label}" />
...
```
code behind:
```c#
namespace Example
{
    public partial class foo : ContentView
    {
        public string Label
        {
            get ;
            set ;
        }
        public foo()
        {            
            InitializeComponent();
            BindingContext = this;
        }
    }
}
```
## 3-bindable-property
first a ContentPage should be created

the Xaml part should contain a property bond to the bindable property of code behind. in this example text property of the Label is bond to the property named Label in code behind.
```xaml
<ViewCell x:Class="Example.DateCell">
    <StackLayout Orientation="Horizontal" Padding="13,0">
        <Label Text="{Binding Label}" VerticalOptions="Center"/>
        <DatePicker Date="1 Jan 2020" HorizontalOptions="EndAndExpand" />
    </StackLayout>
</ViewCell>
```
the code behind should be like below:
```c#
using Xamarin.Forms;
using Xamarin.Forms.Xaml;

namespace Example
{
    [XamlCompilation(XamlCompilationOptions.Compile)]
    public partial class DateCell : ViewCell
    {
        public static readonly BindableProperty LabelProperty =
            BindableProperty.Create("Label", typeof(string), typeof(DateCell));
        public string Label
        {
            get { return (string)GetValue(LabelProperty); }
            set { SetValue(LabelProperty, value); }
        }
        public DateCell()
        {            
            InitializeComponent();
            BindingContext = this;
        }
    }
}
```

then it can be used in another control like this:

```xaml
<ContentPage ...
             xmlns:local="clr-namespace:Example">
    <TableView Intent="Form">
        <TableRoot>
            <TableSection Title="Basics">
                ...
                <local:DateCell Label="Starts" />
                <local:DateCell Label="Ends" />
            </TableSection> 
        </TableRoot>
    </TableView>
</ContentPage>
```
## 4-Converters