### [[See all available options associated with each task|Tasks]]

***

# Introduction

The beauty of Eta is that it takes care of a Big Gulp amount of the Gulp setup. It has a large setup of default configuration that it uses internally to do its work. However! You have the freedom to overwrite and even extend any setting to meet your needs. Put these options inside of your `package.json` file.

*`gulpfile.js`*
```javascript
var gulp = require('gulp');
var eta = require('gulp-eta');

// First param is your instance of gulp
// Second param is your options object
eta(gulp);
```

*`package.json`*
```javascript
{
  "name": "my-project",
  "description": "This project is so sweet",
  // ... all your other package.json stuff
  "eta": {
    "scaffold": {
      "assets: {
        "root": "public"
      }
    },
    "browserSync": {
      "server": false,
      "proxy": "l.my-site"
    }
  }
}
```

`options` is a dictionary. Include all your overrides in it.

*Note:* These options do not replace the entire default configuration object. Rather, it takes the default dictionary and deep merges it with your settings so that it continues to use the default settings that have not been added or overridden by you.

# Understanding the Merge

It is important to understand what is happening when you declare custom configuration.


#### Object literals

Any object literal in the dictionary will be extended, meaning it will either replace a property – as long as it's not another object literal – or add the property if it doesn't exist.

To demonstrate this merge, consider a very small `defaults` object:
```javascript
var defaults = {
  sass: {
    settings: {
      indentedSyntax: true,
      outputStyle: 'nested'
    }
  },
  autoprefixer: {
    browsers: [
      'last 2 versions',
      'safari 5',
      'ie 8',
      'ie 9',
      'android 4'
    ],
    cascade: true
  }
};
```

When declaring your own options:
```javascript
"eta": {
  "sass": {
    "settings": {
      "indentedSyntax": false,
      "indentType": "tab"
    }
  }
}
```

When these are merged the configuration that Eta would use is:
```javascript
{
  sass: {
    settings: {
      indentedSyntax: false, // changed
      outputStyle: 'nested', // remains default
      indentType: 'tab' // added
    }
  },
  // remains default
  autoprefixer: {
    browsers: [
      'last 2 versions',
      'safari 5',
      'ie 8',
      'ie 9',
      'android 4'
    ],
    cascade: true
  }
}
```

#### Arrays

**Any array will be completely replaced with your options array.**

Consider the above `defaults` object. When declaring the following **custom** options:
```javascript
"eta: {
  "autoprefixer": {
    "browsers": [
      "last 2 versions",
      "safari 5",
      "ie 9",
      "android 4"
    ]
  }
}
```

When these are merged the configuration that Eta would use is:
```javascript
{
  sass: {
    // remains default
    settings: {
      indentedSyntax: false,
      outputStyle: 'nested'
    }
  }
  // remains default
  autoprefixer: {
    // array is replaced with the custom one, not extended
    browsers: [
      'last 2 versions',
      'safari 5',
      'ie 9',
      'android 4'
    ],
    cascade: true // remains default
  }
}
```