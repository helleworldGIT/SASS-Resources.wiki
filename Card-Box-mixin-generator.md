### Here you have a mixin that creates boxes or cards as you need:

```scss
//In your mixin.scss or wherever you're creating your mixins
@mixin cardgenerator ($width, $height, $bck-color){
   width: $width;
   height: $height;
   background-color: $bck-color;
}
```

I usually use this with an additional *padding* variable because I like my content to have padding:

```scss
//In your mixin.scss or wherever you're creating your mixins
@mixin cardgenerator ($width, $height, $bck-color,$padding){
   width: $width;
   height: $height;
   background-color: $bck-color;
   padding: $padding;
}
```

### Usage:

```scss
//In your main.scss or wherever you're declaring your styles
.menu{
   @include cardgenerator(200px,200px,black,15px); //Just introduce the values you want to create the box/card!
}
.custom_ad_box{
   @include cardgenerator(800px,800px,transparent,0px);
}
```