# Welcome to the sGlide wiki!

**sGlide** is a jQuery plugin that generates a simple, _light-weight_, feature-rich slider, which can be easily customized and styled using regular CSS. [See it in action](http://www.iframework.net/sGlide/) ■

***

### Usage
Just apply `sGlide()` to an empty `<div>` with a unique identifier. You can leverage this identifier (or class) to style the shell and its components with CSS. Hint: use `.slider_knob` and `.follow_bar` ■

```
$('#slider').sGlide({
	height: 10,
	image: 'knob.png',
	startAt: 70,
	colorStart: '#3a4d31',
	colorEnd: '#7bb560',
	drag: function(o){
		var pct = Math.round(o.value)+'%';
		$('#percentage').html(pct);
	}
});
```

Add a custom knob `image`. For best result, use a PNG and set the slider's `height` lower than that of its knob. For color shifting, add both `colorStart` & `colorEnd`, and give them standard CSS values. Extract slider data from the `drag` callback. Use `drop` instead if you only need data when the handle has been dropped.
***
```
$('#slider').sGlide({
	startAt: 38,
	roundedCorners: false,
	width: 60,
	snapPoints: 9,
	snapMarkers: true
});
```

To get right-angle corners, set `roundedCorners` to false. To enable "snapping", simply set the number of `snapPoints`, and optionally add `snapMarkers` to make the points visible.
***
```
$('#slider').sGlide({
	startAt: 50,
	height: 20,
	snapPoints: 3,
	snapMarkers: false,
	disabled: true
});
```

To disable interactivity, simply set the `disabled` boolean to true. Inject a percentage value to the `startAt` parameter to visually represent the returned data.