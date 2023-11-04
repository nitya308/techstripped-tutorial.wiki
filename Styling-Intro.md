Let's talk about StyleSheets and how to make elements in a screen look the way you want them to!

[Here's](https://snack.expo.dev/@nitya308/styling-tutorial) the same basic app with some styling added to it! I added two boxes (View components) inside the main View and added some Text within each box.


<img width="200" alt="Screen Shot 2023-11-03 at 8 29 08 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/4fb90c56-400b-4ccf-a9cf-0b2902f9b87f">


We'll break down the different types of styles used in this app in this section!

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

<hr>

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

<hr>

# Fonts

This changes how text is displayed. Here are some common properties!

## Family

There are different font families that change how the text looks.
![63f902d89a33f739556ce7bf_6390a12427069c6f46bc3dee_font-1](https://github.com/nitya308/techstripped-tutorial/assets/64368452/f4bf951c-9337-4427-9eb4-9dda14d4f40e)

Here's an example: `fontFamily: 'serif'`
This is how the font looks without and with this style applied.

<img width="287" alt="Screen Shot 2023-11-03 at 3 59 14 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/c7a56b06-eea8-4003-98d5-7f9cf564774a">
<img width="288" alt="Screen Shot 2023-11-03 at 3 59 05 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/a982b1ec-91bc-4ff7-be8f-a8f0ca3c7a5c">

## Size

This changes how big the font is. It usually ranges from 10 to 50.

Example: `fontSize: 30`

## Weight

This changes how bold the font is. Values usually range from "100" to "900".

Example: `fontWeight: "600"`

<img width="286" alt="Screen Shot 2023-11-03 at 4 02 52 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/d4cb2637-6e78-4e46-8f4f-4b7e174e1efb">
<img width="289" alt="Screen Shot 2023-11-03 at 4 02 44 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/c6bf9780-9fbc-4637-8118-42a57827992e">

## Exercise

In the sample, change up the font in the second text box however you want.

<hr>

# Layout

Now we get into layout- this is how elements are arranged and spaced on the page! This includes things like space inside a box, space around a box, the width and height of components and alignments.

## Margin

This is space around an element on the outside. It's usually specified in pixels.

Example: `margin: 24`

You can also specify top, bottom, right and left margins separately.

Example:
```
marginTop: 24,
marginRight: 30,
marginBottom: 5,
marginLeft: 10,
```

## Padding

This is space inside an element. 

Example: `padding: 24`

<img width="286" alt="Screen Shot 2023-11-03 at 4 02 52 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/f02c7c22-d2aa-4369-b82f-a1753b9b48cc">

## Exercise
Change the margin and padding of the boxes in the app. See how it affects where the boxes are placed.

## Width

Sometimes you can specify the width of items on a page! It can be hardcoded in pixels but more commonly, we use percentage.

Example: `width: "50%"`. This means that this box will occupy 50% of the available space on the screen horizontally.

## Height

Similarly you can specify height in percentages or as a number. Note that % values are specified in double quotes and numbers are not. It's quite rare to use percentage for height! We prefer hardcoding this because screen lengths can vary.

Example: `height: 200` or `height: "20%". 

I recommend trying out adding both these styles in the example app.

<hr>

# Flexboxes

This is a really cool feature of web and mobile design. Flexbox is a tool used to organize elements in rows and columns. 

[Here's](https://snack.expo.dev/@nitya308/flexbox-tutorial) an example for how it works. I've created 3 orange boxes and we're going to organize them into rows or columns using flex.

If you want to put elements in rows or columns using flexbox, you need a **container** first!. In this example, we created a style called `container`. Here are some properties it needs:

## flexDirection
This decides which direction we want to stack items in! By default the flex direction is `column`. This means that any boxes inside this element will be stacked in columns. In my example, I've stacked my boxes in rows. 

The two options are:
`flexDirection: 'row'` or `flexDirection: 'column'`

<img width="500" alt="align" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/f48bb1a9-1919-440a-8601-b0186772d650">

## gap
This specifies how much gap we want between elements in our row or column. Usualy between 1 and 10 units.

Example: `gap: 10`

<img width="400" alt="align" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/d7b16ad4-78ec-45f7-9fc0-4401a032c164">

## justifyContent

This specifies how elements are arranged along the primary axis. Primary axis just means the primary direction. So if it's a row, the primary axis is the horizontal one. If the flexDirection is column, the primary axis is vertical.

Here are the options for justifyContent

* `flex-start`: (default value) this pushes everything to the start of the axis

* `flex-end`: this pushes everything to the end

* `center`: this puts items in the center

* `space-between`: maximize space between children

* `space-around`: maximizes space around children

* `space-evenly`: puts equal space between and around children

<img width="600" alt="align" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/e6756630-87f9-497f-97be-403c2f1cc680">

## alignItems

This specifies how elements are arranged along the perpendicular axis. This is just the axis opposite to the flex direction. So if it's a row, the perpendicular axis is the vertical one. If the flexDirection is column, the primary axis is horizontal.

This has the same options as justifyContent!

<img width="600" alt="align" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/f8290b0a-3cfb-4341-b359-8318a03ac89b">


### A fun game to practice

[Here's](https://flexboxfroggy.com/) a game to help you get familiar with these concepts and practice!


## the flex property

This is a propoerty typically assigned to child elements (elements inside a container). It decides how much space each element in a row or column will occupy if you don't want to specify a fixed height!

Notice that our container in the example above has `flex: 1`. This means that this container will occupy all the available space in it's column. Since it is the only thing in its column, it occupies a 100% of the height of the screen!

[Here's](https://snack.expo.dev/@nitya308/flex-example-1) an example where child elements have different flex values. Play around with different flex values. 

If you have three elements in a row with `flex: 1`, each element will occupy 1/3rd of the space. This is really helpful when you're trying to create a layout where you have many elements that need to be of equal width.

If you have two elements in a row with `flex: 1` and `flex: 2`, there are 3 total units of space. The first box will take up 1 unit and the second box will take up 2 units.

Let's say you were designing this UI:

<img width="220" alt="Screen Shot 2023-11-03 at 10 15 00 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/60d2c664-8dcf-4d22-bf48-35ad7a09bba1">

Ecah box here inside the container would have `flex:1`. Since each box has `flex: 1` and there are 3 boxes in a row, they each occupy 1/3rd of the space.

<img width="220" alt="Screen Shot 2023-11-03 at 10 15 00 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/787fcc91-e8bb-4d9c-85f7-cb6d189a839b">


# Additional Cool styles

Here are some really cool additional properties:

Test them out by adding them to a box and see what they do!

* borderRadius
* shadowColor and shadowOpacity
* textAlign (use this on a <Text> component)



