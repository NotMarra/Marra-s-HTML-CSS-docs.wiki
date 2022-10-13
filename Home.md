## Home

Now here is a list of what you can find here:

* [Navbars](https://github.com/NotMarra/Marra-s-HTML-CSS-docs/wiki/Navbars)
* Grid system
* Buttons
* Container

It is possible that there will be an update in main.css earlier than here, or I just didn't want to write it.

How to import? Its easy!

1. Link css to head 

`
https://rawcdn.githack.com/NotMarra/Marra-s-HTML-CSS-docs/bb48a1f1422612847af50ae698999f866529bb63/main.css
`

2. Add to bottom of body part this javascript (note: if you add it to head, it may do not work)
 
`
https://rawcdn.githack.com/NotMarra/Marra-s-HTML-CSS-docs/bb48a1f1422612847af50ae698999f866529bb63/main.js
`


## Variable overrides

Current variables:
```
    --primary
    --primary-hover
    --light
    --dark
```
How to change it?

Simply add this to your css file and replace colors
```
:root {
    --primary: #0390fc;
    --light: #EEEEEE;
    --dark: #212121;
}
```

## Grid system

Yes, there is now a grid system here too, it's just in the testing phase.

Here is the code to put it in html

```
<div class="grid"> 
   <div class="grid-item">
      <div class="grid-item-header">
         <h1>I want everything</h1>
      </div>
       <div class="grid-item-text">
         <p>Here is some text</p>
      </div>
      <div class="grid-item-buttons">
         <button class="btn">Yeah!</button>
      </div>
   </div>
</div>
```