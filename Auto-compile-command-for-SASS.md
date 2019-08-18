## Here is a command that makes SASS autocompile everytime you save your styles.

You'll need the following structure:
```scss
·css
  main.css // Don't write ANYTHING here! Here we will compile our scss code.
  main.scss // You must write your styles here :)
```

This means you (obviously) need the **.scss** file where you'll write your scss/sass code and your **.css** file where scss/sass must be writen in.

Open the project in your console and write:
```
sass main.scss:main.css --watch
```

Now SASS will be autocompiled everytime you save (ctrl+s) or file->save your styles. Just make sure to use ctrol+c+s to stop the script before closing your project.