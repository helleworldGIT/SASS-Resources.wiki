### Here you'll find the kind of structure I use on my SASS projects.

I like the ITCSS style. 

#### In case you *DON'T KNOW* what ITCSS is

This is a way of organizing the structure of your styles in a project. [Here](https://www.xfive.co/blog/itcss-scalable-maintainable-css-architecture/) you'll find a nice article about it. I use my own version of it (as most of users I suppose).

ITCSS main guide I use (and their original names):
```scss
[] Settings file: All variables.
[] Tools file: All mixins.
[] Generic file: File where all mixins+variables are included in their respective classes/elements.
[] Elements file: Styles that overwrite HTML main styles that are global (h1, h2, a, lists style reset...).
[] Components file: Static styles that never will change. Such as the footer.
```

### Partials are your friends

Partials start with "_" in the name: f.ex "_responsive.scss". This files will be read-and-use-only when compiling the code, but won't be literally compiled into our final CSS file. (For example, we won't have any empty @mediaquery in our final .css code compiled from "_responsive.scss").

#### Final folders structure:

```scss
·css
  main.css // Where all will be compiled.
  main.scss // This would be the "Generic" file, where we import all our variables+mixins to compile into main.css.
  _variables.scss // All our variables. This would be our "Settings" file.
  _mixins.scss // All our mixins. This would be our "Tools" file.
  _reset.scss // This would be the "Components" file. We can reset HTML styles we want here (a, h1, h2, etc.)
  _components.scss // Where our static styles will rest. Such as the footer style, which should never change.
```

### This is only my version and how I use it. Search and investigate, go ahead, create your own style or just use the original version, do whathever you do but make sure it makes you happy. I just use my own style because I think original names were not intuitive enough for me.