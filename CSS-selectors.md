# CSS
CSS describes how HTML elements are to be displayed on screen.

## Applying CSS styles
* Grouping

`h1, p {}`

#### Combining
`div.myclass {}`

#### Universal selector 
`* {}` 
This is considered to be a bad practise since it lower the performance (styles should be applied to each 
element, booo)

#### Attributes
`a[target="_blank"] {}`

#### Regex in css selectors

`^` - start

`$` - end

`*` - any

```
[href*="google"] {}
[href^="https:"] {}
[href$=".com"] {}
```

#### Dynamic pseudo classes
```
a:link
a:active
a:hover
a:visited
a:focus
```

#### Pseudo classes of state
```
:enabled
:disabled
:checked
:indeterminable
:read-only
:valid
```
#### Structural pseudo classes
```
:first-child / :last-child 
:nth-child() / :nth-last-child()
:nth-child(odd) / :nth-child(even) / :nth-child(formula)
:first-of-type / :last-of-type
:nth-of-type() / :nth-last-of-type()
:only-child
:only-of-type
:empty
```
First-of-type will match the first element of its type, for instance,
`p: first-of-type {}` find the first p, even if the element is not the first child of its parent.

The pseudo-classes that has `last` selector is not effective to use, since browser should iterate through 
all the items and only after it finds the end of the document, it considers what was last and it applies 
the rule.

`:nth-child(formula)` is used according to the following formula: `(an + b) `, where

a - cycle size

n - counter

b - offset value

#### Selectors of pseudo-elements
```
:first-letter
:fitst-line
:before
:after
```

Usage: `p:first-letter {}`

#### Parenting

```
div li {} // all desendants of div
div>p {} // only direct desendants of div
```
#### Siblings and neighbors

```
h1 + p {} // immediately placed after
input ~ div {} // preceded by input somewhere
```

#### Not
```
td: empty {}
td: not(:empty) {}

```
