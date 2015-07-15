# Usage

**js/templates/mytemplate.ejs**

```ejs
<h1><%= title %></h1>
<h2><%= subtitle %></h2>
<p><%= body %></p>
```

**js/views/mypage.js**

```javascript
    // get a reference to the template
var mytemplate = require('../templates/mytemplate.ejs'),
    title = 'Here\'s the title',
    subtitle = 'This is a sweet subtitle',
    body = 'Lorem ipsum...';

// call the template passing in the data
mytemplate({
  title: title,
  subtitle: subtitle,
  body: body
});
```