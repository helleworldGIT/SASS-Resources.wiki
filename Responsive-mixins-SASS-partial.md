### In this section I include my Responsive partial. I use this for *EVERY* project, since this values work nice for me. 
This should be created as a partial SASS file and included in your SASS main file. This means:

#### Folders structure:
```scss
·css
   _responsive.scss // <- It should be copied here.
   main.scss // <- And included here.
·assets
  fonts
  images
...
```

### How to include it? This way:
```scss
// main.scss file
@include "responsive";
```

### Template:

```scss
//_responsive.scss file
// == RESPONSIVE ==
@mixin xs-screen {
	@media only screen and (max-width: 480px){
		@content;
}
}
@mixin s-screen {
	@media only screen and (max-width: 768px){
		@content;
}
}
@mixin m-screen {
	@media only screen and (max-width: 992px){
		@content;
}
}
@mixin l-screen {
	@media only screen and (max-width: 1200px){
		@content;
}
}
// == /RESPONSIVE ==
```