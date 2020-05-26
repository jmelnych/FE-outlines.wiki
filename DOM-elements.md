## Elements inline vs block

### Block elements
* Block elements take 100% width
* We can apply margins
* Margin collapse: for elements that layout one after another. Fix (add a border for a parent)

`div, p, ul, h1-h6, form, fieldset, blockquote...`

### Inline elements
* Inline take the width of its content
* We can apply only right/left margins

`span, a, img, button, input, label, select, textarea...`

## Display

### Display: none
Means that the tag in question will not appear on the page at all (although you can still interact with it 
through the dom). There will be no space allocated for it between the other tags.

### Visibility: hidden
Means that unlike `display:none`, the tag is not visible, but space is allocated for it on the page. The tag 
is rendered, it just isn't seen on the page.


## Box model
![box-model](box.png)

## Box-sizing
Defines how the width and height of an element are calculated.
Default value: content-box

### Content-box
* Includes content only!

### Border-box
* Includes the padding and border size

## Floats
* Block elements do not see float elements
* Inline elements do

```
<div class="clearfix">
    <div class="float">First</div>
    <div class="non-float">Second</div>
</div>
<div class="after-float">Third</div>
```
Micro-clearfix
```
.float {
    float: left;
}

/* .clearfix::after {
    content: '';
    display: table;
    clear: both;
}
 */
```
## Ways to center element horizontally

1. `display: flex; justify-content: flex-center;` (for parent)
2. `margin: 0 auto` (for child, only if the child has width)
3. `position: relative; left: 50%; transform: translateX(-50%);` (for child)
4. `position: absolute;
        margin-left: auto;
        margin-right: auto;
        left: 0;
        right: 0;` (for child)
 5. `text-align: center;` (for parent)
 and `display: inline-block` (for child)

### Ways to center element vertically
1. `display: flex; align-items: center;` (for parent) Don't forget that element parent itself has to have a 
certain height to notice the effect.
2. Trick with transform will do for the child, in this case `translateY(-50%);`;
3. `vertical-align: middle;` (for child)

### Way to center absolute positioned text inside another pin so its always in center even the width changes
1. `display: relative` for parent component
2. `display: absolute` for child, and the child should have fixed width 
3. align it inside using left/right top/bottom properties

## Z-index
* Element with non-static positioning always will be above static element
* Element with positive z-index always will be above element without it
* On the same level the last element will be the highest one
* Use variables for z-index while using many z-indexes

![cheatsheet](x-index.png)


* Stacking context of z-index

## Units: em and rem

`Em`s and `rem`s computed based on another upper element.
* For `rem` it's root element (usually, it is `html` or `body`) 
* From `em` it's a parent element

``` 
html { font-size: 16px }
h1 { font-size: 2em } /* 16px * 2 = 32px */
```

Although this is possible, it’s often a bad idea to set font-size in the `<html>` to a pixel value because
it overrides the user’s browser settings.
For most users (and browsers), **a font-size of 100% would default to 16px unless they change the default
font-size** through their browser settings. It’s rare that anyone would do that though.

More on when to better use `rem` and `em` for font-size, margin and padding 
[here](https://zellwk.com/blog/rem-vs-em/).

# Inputs

`input type="text" name="name" value=""`

## Types
* radio
* number
* password
* checkbox
* color
* date
* month
* time
* week
* email
* file

## Input restrictions
* disabled
* required
* min
* max
* maxlength
* size
* value
* pattern
* readonly
* step* 

