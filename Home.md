# Facolors
Facolors has colors for <a href="https://icons.getbootstrap.com/"><i class="fab fa-bootstrap" aria-hidden="true"></i> Bootstrap</a> and <a href="http://fontawesome.com/"><i class="fab fa-font-awesome" aria-hidden="true"></i> Font Awesome</a> icons. It is available on <a href="https://github.com/hermajan/facolors" title="View Facolors on GitHub."><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>.
	
## Installation
Install your desired icon pack:
* Bootstrap icons - see [Install](https://icons.getbootstrap.com/#install)
* Font Awesome
  - you need to have Font Awesome icons in version [4.7](https://fontawesome.com/v4.7.0/icons/) or [5](https://fontawesome.com/icons)
  - for version 5 see [Installing Font Awesome](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers#installing-free)

Install this project via one of package managers:
* [Composer](https://getcomposer.org) - `composer require hermajan/facolors`
* [npm](https://www.npmjs.com) - `npm install @hermajan/facolors`

## Usage
Include it in your project with SASS or CSS:
* Import [SASS](https://sass-lang.com) file from [`scss/facolors.scss`](https://github.com/hermajan/facolors/blob/master/scss/facolors.scss) to your project like this:
```scss
@import "vendor/hermajan/facolors/scss/facolors"; // installation via Composer
@import "node_modules/@hermajan/facolors/scss/facolors"; // installation via npm
```
* Load CSS file from [`css/facolors.css`](https://github.com/hermajan/facolors/blob/master/css/facolors.css) in your page via HTML tag like this:
```html
<link rel="stylesheet" href="vendor/hermajan/facolors/css/facolors.css"> <!--  installation via Composer -->
<link rel="stylesheet" href="node_modules/@hermajan/facolors/css/facolors.css"> <!--  installation via npm -->
```

Then selected icons will be colored. List of icons with colors is in this project [sass files](https://github.com/hermajan/facolors/tree/master/scss). Rendered examples is on [website](https://hermajan.net/facolors/#examples).