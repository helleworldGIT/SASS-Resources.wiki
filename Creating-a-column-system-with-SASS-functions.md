# Creating a column system in SASS

We all know frameworks that have their own grid/column system (such as Bootstrap, Bulma CSS, and beyond). With SASS we can create a simple but efficient column system based in our needs/objectives. Here we go.

## The function is as follows
```scss
@for $i from 1 through 6 {
	.col-#{$i} {
		width: $i * 2em;
        }
}
```

We'll be using a **for** loop to create the grid. In this case, we'll have 6 columns. In case you'd like 12 columns just change from 1to6 to 1to12:
```scss
@for $i from 1 through 12 {
	.col-#{$i} {
		width: $i * 2em;
        }
}
```
**WARNING** These columns above will be **progressive**, not responsive. In case you'd like same-width-columns you must modify the **width** of the columns inside the **for loop**.

## Here is an example of a 12-columns grid with the same width + the container of the columns:

```scss
//SCSS
@for $i from 1 through 12 {
    //Grid creation with a custom width and height.
	.col-#{$i} {
        width: 100 * 2em;
        display: inline-block;
        height: 1200px;
    }
}
//Container to create the grid with the columns
.container{
        display: flex;
        justify-content: center;
}
```

## The following is a real use-case.
You'll find below a column-system with same width that is responsive and have styles. You can paste this code and play with it as much as you want.

**SCSS** :

```scss
// == CUSTOM FONT FROM GOOGLEFONTS ==
@import url('https://fonts.googleapis.com/css?family=Lexend+Giga&display=swap');
// == /CUSTOM FONT FROM GOOGLEFONTS ==

// == RESPONSIVE TEMPLATES ==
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
// == /RESPONSIVE TEMPLATES ==

// == MAIN PAGE STYLES ==
body{
    //Container to create the grid with the columns
    .container{
        display: flex;
        justify-content: center;
        //Columns responsive part
        @include s-screen{
            display: block;
        }
        @include m-screen{
            display: block;
        }
    }
}
*{
    padding: 0;
    margin: 0;
}
// == /MAIN PAGE STYLES ==

// == FUNCTION TO CREATE COLUMNS ==
@for $i from 1 through 12 {
    //Grid creation
	.col-#{$i} {
        width: 100 * 2em;
        display: inline-block;
        height: 1200px;
        //Styling the p inside every column
        p{
            text-shadow: 3px 2px 3px navy;
            text-align: center;
            color: #a8ff3e;
            font-weight: bold;
            font-family: 'Lexend Giga', sans-serif;
            padding-top: 15px;
            @include s-screen{
                display: block;
                margin: auto;
                padding: 15px;
            }
            @include m-screen{
                display: block;
                margin: auto;
                padding: 15px;
            }    
        }
        //Making the columns responsive inside the wrapper
        @include s-screen{
            display: block;
            height: 400px;
            width: auto;
        }
        @include m-screen{
            display: block;
            height: 400px;
            width: auto;
        }    
}
}
// == /FUNCTION TO CREATE COLUMNS ==

// == COLUMN COLORS ==
.col-1{
    background-color: #fcfafa;
}
.col-2{
    background-color: #ebfffb;
}
.col-3{
    background-color: #daf1f9;
}
.col-4{
    background-color: #b1e8ed;
}
.col-5{
    background-color: #64c4ed;
}
.col-6{
    background-color: #4f81c7;
}
.col-7{
    background-color: #8140d6;
}
.col-8{
    background-color: #ed1250;
}
.col-9{
    background-color: #ff5858;
}
.col-10{
    background-color: #ff8080;
}
.col-11{
    background-color: #ffb997;
}
.col-12{
    background-color: #fffcc1;
}
// == /COLUMN COLORS ==
```

**HTML** : 

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet" href="css/main.css"> <!-- CSS LINK -->
    <title>Columns test</title>
</head>
<body>
    <div class="container">
        <div class="col-1">
            <p>
                1
            </p>
        </div>
        <div class="col-2">
            <p>
                2
            </p>
        </div>
        <div class="col-3">
            <p>
                3
            </p>
        </div>
        <div class="col-4">
            <p>
                4
            </p>
        </div>
        <div class="col-5">
            <p>
                5
            </p>
        </div>
        <div class="col-6">
            <p>
                6
            </p>
        </div>
        <div class="col-7">
            <p>
                7
            </p>
        </div>
        <div class="col-8">
            <p>
                8
            </p>
        </div>
        <div class="col-9">
            <p>
                9
            </p>
        </div>
        <div class="col-10">
            <p>
                10
            </p>
        </div>
        <div class="col-11">
            <p>
                11
            </p>
        </div>
        <div class="col-12">
            <p>
                12
            </p>
        </div>
    </div>
</body>
</html>
```