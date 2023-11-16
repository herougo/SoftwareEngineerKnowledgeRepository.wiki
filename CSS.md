# CSS

Source:

- Codevolution HTML and CSS Tutorial 20-37: https://www.youtube.com/playlist?list=PLC3y8-rFHvwiLG5IsOAxDkacPGPVYZlOT

### Color, Background, Font

```HTML
<!DOCTYPE html>
<html>
    <head>
        <style type="text/css">
            h1 {
                color: red; <!-- alternative values #ff0000 or rgb(255,0,0)
                text-align: center; <!-- other values: left, justify, right -->
            }
            body {
                background-image: url("chandler.jpg");
                background-repeat: no-repeat;     <!-- counteracts default behaviour to repeat the image -->
                background-position: 500px 100px; <!-- 500 from left and 100 from top -->
            }
            p {
                font-family: Georgia, Verdana, Serif;  <!-- uses font which is supported trying from left to right -->
                font-style: italic;  <!-- italicizes the text -->
                font-size: 36px
                font-weight: bolder; <!-- thickness of the letters (other values include bold, lighter) -->
            }

            p {
                line-height: 1.5
            }
        </style>
    </head>
    <body>
        <h1>This is red</h1>
        <p>This is text</p>
    </body>
</html>
```

Omitted:

- letter-spacing, word-spacing

```HTML
<!DOCTYPE html>
<html>
    <head>
        <style type="text/css">
            a:link {
                color: blue;
            }
            a:hover {
                color: red;
            }
            a:active {
                color: orange;
            }
            a:visited {
                color: purple;
            }
        </style>
    </head>
    <body>
        <h1>This is a heading</h1>
        <p><a href="chandler.html">Click Me</a></p>
    </body>
</html>
```

![Margin-Border-Padding Model](https://upload.wikimedia.org/wikipedia/commons/7/7a/Boxmodell-detail.png)