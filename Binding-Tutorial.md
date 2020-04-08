# Binding in Xamarin

This document contains tutorial topics about binding in Xamarin.

1- [Xaml binding to a property of a component in the same page (Intra-Binding)](#1-intra-binding)


## 1-Intra-Binding

''' xaml
             <StackLayout Grid.Row="0" HorizontalOptions="Center" VerticalOptions="Center">
                <Label 
                    Text="{Binding
                    Source={x:Reference Slider},
                    Path=Value, StringFormat='Value is: {0:F2}'}"
                    />
                <Slider WidthRequest="100" x:Name="Slider"/>
            </StackLayout>
'''