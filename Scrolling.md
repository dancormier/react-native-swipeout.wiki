## Detect scrolling to prevent accidental swipeouts

#### Set an initial boolean state for scrolling

```javascript
getInitialState: function() {
  return {
    scrollEnabled: true
  }
}
```

#### Create a function to change scroll state
```javascript
_allowScroll: function(scrollEnabled) {
  this.setState({ scrollEnabled: scrollEnabled })
},
```

#### Connect scrollEnabled prop to scroll state
`scrollEnabled` can be set for `ScrollView` or `ListView` and will disable scroll when set to false.
Swipeout `scroll` returns false when swiping horizontally and true when swiping vertically.

```javascript
<ScrollView scrollEnabled={this.state.scrollEnabled}...>
 <Swipeout scroll={event => this._allowScroll(event)}>...</Swipeout>
<ScrollView/>
```