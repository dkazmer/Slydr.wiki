# Welcome to the sGlide wiki!

**sGlide** is a jQuery plugin that generates a simple, _light-weight_, feature-rich slider, which can be easily customized and styled using regular CSS. [See it in action](http://www.webshifted.com/sGlide/) ■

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
	buttons: true,
	drag: function(o){
		var pct = Math.round(o.value)+'%';
		$('#percentage').html(pct);
	},
	onButton: function(o){
		var pct = Math.round(o.value)+'%';
		$('#percentage').html(pct);
	}
});
```

Add a custom knob `image`. For best result, use a PNG and set the slider's `height` lower than that of its knob. For color shifting, add both `colorStart` & `colorEnd`, and give them standard CSS values. Extract slider data from the `drag` callback. Use `drop` instead if you only need data when the handle has been dropped. `onSnap` is available as of v1.8.5, and `onButton` & `onload` as of v1.9.0. The `buttons` setting flanks the slider with &minus;/+ buttons, and also enables `onButton`. To enable the keyboard arrow controls, just add `data-keys="true"` to the main shell.
***
```
$('#slider').sGlide({
	startAt: 38,
	pill: false,
	width: 60,
	snap: {
		points: 9,
		markers: true
	}
});
```

To get right-angle corners, set `pill` to false. To enable snapping, set the number of snap points (1-9), and optionally show or hide its markers. Additionally, you can set the boolean for `hard` snapping, **or** the boolean to snap `onlyOnDrop`.
***
```
$('#slider').sGlide({
	startAt: 50,
	height: 20,
	snap: {
		points: 3,
		markers: false
	},
	disabled: true
});
```

To disable interactivity, simply set the `disabled` boolean to true. Inject a percentage value to the `startAt` parameter to visually represent your data.
***
```
$('#slider').sGlide({
	startAt: 33.33,
	flat: true,
	width: 300,
	unit: 'px',
	snap: {
		points: 4,
		markers: true,
		hard: true
	},
	vertical: true,
	showKnob: false
});
```

Want a `vertical` bar? Set the boolean property to true. Note: the width and height settings function as though the slider is still in its default horizontal state. Apply margin styles on the shell to position it properly. Hide the handle by setting the `showKnob` property to false.