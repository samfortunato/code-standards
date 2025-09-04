# html

order your tag attributes like arguments

ex. BAD:
```html
<script type="module" src="./index.js"></script>
```

ex. GOOD:
```html
<script src="./index.js" type="module"></script>
```

you are saying:
"this is a script. the source is this file. the type of the script is a "module".

the fact that the script is a "module" is LESS important than the source of the script in the first place!

you are ordering in terms of IMPORTANCE. do this?!
