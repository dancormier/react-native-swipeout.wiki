###Prevent accidental swipeouts and scrolling with the following:
Note: See [example/index.ios.js](https://github.com/dancormier/react-native-swipeout/blob/master/example/index.ios.js) for a detailed example.

```
getInitialState: function() {
  return { scrollEnabled: true }
}
...
allowScroll: function(scrollEnabled) {
  this.setState({ scrollEnabled: scrollEnabled })
},
...
//  Swipeout parent
<ScrollView scrollEnabled={this.state.scrollEnabled}...>
  // Swipeout element with scroll prop
 <Swipeout scroll={event => this.allowScroll(event)}>...</Swipeout>
<ScrollView/>
```