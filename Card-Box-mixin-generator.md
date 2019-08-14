### Here you have a mixin that creates boxes or cards as you need:

```scss
@mixin cardgenerator ($width, $height, $bck-color){
   width: $width;
   height: $height;
   background-color: $bck-color;
}
```

I usually use this with an additional *padding* variable because I like my content to have padding:

```scss
@mixin cardgenerator ($width, $height, $bck-color,$padding){
   width: $width;
   height: $height;
   background-color: $bck-color;
   padding: $padding;
}
```

### Usage:

```scss
.menu{
   @include cardgenerator(200px,200px,black,15px); //Just introduce the vañues you want to create the box/card!
}
.custom_ad_box{
   @include cardgenerator(800px,800px,transparent,0px);
}
```