##Fonts

There are two files you will be working with. `/utils/_fonts.scss` and `/utils/_symbols.scss`.

For an in-depth guide on `@font-face` and fonts in general see the 40D wiki posts:
* [How to utilize @font-face Fonts](http://wiki.40digits.net/resources/how-to-utilize-font-face-fonts/)
* [How to create and utilize icon fonts with Fontello](http://wiki.40digits.net/resources/how-to-create-and-utilize-icon-fonts/) (some information is out-dated)

#### fonts.scss

Depending on the font service utilized, some or all of the options would apply to the project. Generally speaking when using a service like fontsquirrel.com or fonts.com, you'll end up utilizing a `@font-face` font. 

Right underneath the `@font-face & @import` all of your font imports should be placed.

```scss
//---------------------------------
// @font-face & @import
//---------------------------------

@font-face {
  font-family: 'Font Family Name';
  src:url('assets/fonts/font-folder-name/font-file.eot');
  src:url('assets/fonts/font-folder-name/font-file.eot?#iefix') format('embedded-opentype'),
      url('assets/fonts/font-folder-name/font-file.woff') format('woff'),
      url('assets/fonts/font-folder-name/font-file.ttf') format('truetype');
  font-weight: 400;
}
```

When adding custom fonts, utilize these guidelines:

* Place all fonts into their own unique folder.
* If you need to, you can change the font-family name to something more readable. 

When using services such as Typekit or Google Fonts, you need not worry about font imports. However, you should define variables and or placeholders to use fonts easier.

**Font Options**
```scss
// Variables best utilized for font services without family grouping.
$font-regular: 'Regular Font Family Name', sans-serif;
$font-light: 'Light Font Family Name', sans-serif;
$font-bold: 'Bold Font Family Name', sans-serif;

// Variables best utilized for font services with family grouping.
$font-name-one: 'Font Name One', sans-serif;
$font-font-two: 'Font Name Two', sans-serif;
```

Depending on the font service, some of the font family names will be grouped and some not. For the most part, Google Fonts and Typekit will have font family grouping, Fonts.com has the option as well, but it tends to be a bit buggy. 

When using Fonts.com, you would define your font variables based off of the the style. The reason being so that Fonts.com uses an unique font family names for each font style. Instead of writing all of them out, you can assign them to a variable.

If font family grouping is present, you want to use the later. Assign each font family name to a font variable. 

Some examples:
```scss
// Without family grouping
$proxima-black: 'Proxima N W15 Black', sans-serif;
$proxima-bold: 'Proxima N W15 Bold', sans-serif;
$proxima-light: 'Proxima N W15 Light', sans-serif;
$proxima-regular: 'Proxima N W15 Reg', sans-serif;
$proxima-semibold: 'Proxima N W15 Smbd', sans-serif;

// With family grouping
$font-nexa: 'Nexa W01', sans-serif;
$font-helvetica: 'Helvetica Neue', sans-serif;
```

**Font List Map**
```scss
// Font List Map
$fonts: (
  fontone: (
    regular: $font-regular,
    light: $font-light,
    bold: $font-bold
  ),
  fonttwo: (
    regular: $font-regular,
    light: $font-light,
    bold: $font-bold
  )
);
```
The font list map is best used with fonts that do not have family groupings. It's an array of fonts, and we define the font name as well as their weights.

A working example based off of our Proxima font would look something like this;

```scss
// Font List Map
$fonts: (
  proxima: (
    light: $proxima-light,
    regular: $proxima-regular,
    sembibold: $proxima-semibold,
    bold: $proxima-bold,
    black: $proxima-black,
  ),
  helvetica: (
    regular: $helvetica-regular,
    light: $helvetica-light,
    bold: $helvetica-bold
  )
);
```

And to pull a font, you would use the following.

```scss
.class-one {
  font-family: setfont(proxima)
}
.class-two {
  font-family: setfont(proxima, light)
}
```

By default if you only use the font name, it will default to the regular style. If you add a second variable, it should reflect the weight that you assigned in your font list map.

#### Font Mixin

An alternative to the function, you could utilize a mixin to pull in the family and any weights associated with it. 
```scss
// Font Mixin
@mixin setfont($family: sans-serif, $weight: normal) {
  // Default Font Stack
  @if $family == "default" {
    font-family: Arial, "Helvetica Neue", Helvetica, sans-serif;
  }
  // Font One
  @if $family == "font-one" {
    font-family: $font-name-one;
  }
  // Font Two
  @if $family == "font-two" {
    font-family: $font-name-two;
  }
  font-weight: $weight;
}
```

Mixin usage:

```scss
.class-one {
  @include setfont(font-one);
}
.class-two {
  @include setfont(font-two, 500);
}
```

You should note that with family grouping, you will be using the same font family name, but instead you will be assigning a weight to associate the correct font. 