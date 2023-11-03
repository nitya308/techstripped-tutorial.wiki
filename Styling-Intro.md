Let's talk about StyleSheets and how to make elements in a screen look the way you want them to!

[Here's](https://snack.expo.dev/@nitya308/styling-tutorial) the same basic app with some styling added to it! I added two boxes (View components) inside the main View and added some Text within each box.

I'll break down the different types of styles used in it in this section

# How to write styles

Just a reminder from our last module that in React Native, we use the component called `Stylesheet` to apply styles

This is how we use it:

```
import {StyleSheet} from 'react-native';
```
Creating a stylesheet looks like this:

```
const styles = StyleSheet.create({
  style1: {
    backgroundColor: 'yellow',
    borderColor: '#20232a',
    fontSize: 30,
  },
  style2: {
    write different styles here
  }
})
```
You'll see this format used in the [example](https://snack.expo.dev/@nitya308/styling-tutorial). Each style that you write is a pair with the name of the property such as `backgroundColor` and the value such as `yellow`.

Now `style1` and `style2` are different styles that can be applied to any components. Practice adding your own styles to the example code as you go through this section.


# Colors

You can apply colors to different elements on your screens. 

You can specify basic colors in words- 'red', 'blue', 'green' etc or use hex codes which are 6 digit codes that represent a color. You can generate them [here](https://htmlcolorcodes.com/).

## Background Color
This changes the entire background color of a box
```
backgroundColor: 'red',
```

## Color (text color)
This changes the color of any text inside a given element. It only works for `<Text>` components, so make sure that when you use this style, it's always assigned to a `<Text>` component.
```
color: 'white',
```

## Border Color
This changes the color of a border of a box.
```
borderColor: 'black'
```
This is usually used in conjunction with `borderWidth` because by default, any box has a border width of 0. This means that the border is invisible. In our example we have:
```
borderWidth: 4,
borderColor: '#20232a', // this is a hex code for a shade of blue
```

## Exercise
In our [example](https://snack.expo.dev/@nitya308/styling-tutorial), we've used some colors for different boxes. Play around with it and change the text color or the background and border color of some of the boxes. Add a border to `box2` and change the font size and color of the text in the second box as well.

# Fonts

This changes how text is displayed.

## Family
## Size
## Weight

# Layout
Margin
Padding
Width
Height

# Flexboxes




