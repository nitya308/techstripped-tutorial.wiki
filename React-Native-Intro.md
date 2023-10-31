Now we're ready to get started with building mobile apps!

![2DV](https://github.com/nitya308/techstripped-tutorial/assets/64368452/28f74872-a227-431b-80e8-c37dd47bd2c8)

At the DALI Lab, we use **Expo Go**, a really cool tool which helps us bundle and run React Native code. 

# A Basic Expo Go App

[Here's](https://snack.expo.dev/@nitya308/183aa1) a really basic Expo Go app. Let's break it down!

`App.tsx` is the main screen of the map. This is your homepage- from here you link other screens and build out your app.

For this tutorial we'll work with just this one screen. Let's go over the elements on it.

# Components

React Native works on a components system! This means that there is a library of UI components (boxes, text boxes) etc available to you to use. Think of these components as different types of bricks available to you to build a building.

[Here](https://reactnative.dev/docs/components-and-apis#basic-components) are some common components used in React Native.

<img width="500" alt="Screen Shot 2023-10-30 at 10 18 03 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/4ed50b0c-ff0f-4965-abfc-c950a9d327ff">

Let's go over them!

## View
These are the most fundamental component for building an app. Think of a view as a box! It can have anything else inside it, more boxes, text or anything else!
```
<View>
  {other content inside the box}
</View>
```

This format is called using "tags". `<View>` is the opening tag and `</View>` is the closing tag. Anything in between is whatever we want to put inside the view box.


## Text
This is something that holds any text inside it. The syntax is:
```
<Text>Hello, world!</Text>
```

Similarly, this also uses tags. `<Text>` is the opening tag and `</Text>` is the closing tag. Anything in between is whatever words we want to display. 

Often times, we'll put text inside of a view box. For example in our [basic app](https://snack.expo.dev/@nitya308/basic-app-1) we have,
```
<View>
  <Text>Hello, world!</Text>
</View>
```


## Stylesheet
A style sheet helps us add styling to any another components. Styles are anything that dictate how components should look. It can be a background color, font size, placement on the page (left/right/center) and more.

How you use a StyleSheet is:
```
const styles = StyleSheet.create({
  style1: {
    your styles are written here
  },
  style2: {
    write different styles here
  }
})
```
Now you can give `style1` to one component and `style2` to a different component.

To give a style to a component we use the following syntax: `style={styles.style1}`. 

For example, in our basic app we write `<View style={styles.container}` to apply the style name `container` to the given View box. Now the box takes on all the properties defined in `styles.container`. If we say that the background color of `container` should be blue, the View box will have a blue color.

<img width="300" alt="Screen Shot 2023-10-30 at 10 41 13 PM" src="https://github.com/nitya308/techstripped-tutorial/assets/64368452/d8f3ad58-1c19-4e71-815a-2ea7bbcc448d">


# Next module

You might be wondering what the styles in container actually mean. What is `flex`? And what is `align center`? In the next module let's go into more detail on styling and how we apply it!

