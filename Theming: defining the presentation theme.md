We have pointed out that MaTiSSe.py has an extremely friendly theme handling. In general, to define and to handle a MaTiSSe.py theme the user does not need to be a html/css guru. However, some basic knowledge of html/css can be useful at least at the beginning. In particular, it can be useful to know some very common css style selectors. The following style options should be very common in any style definition:

+ `width` is the width of element you are styling;
+ `height` is the height of element you are styling;
+ `padding` for padding the contents of the element you are styling;
+ `background` is the background of element you are styling: it can be a color, a gradient, an image, etc...;
+ `color` is the color of the text inside the element you are styling;
+ `display` is way your contents are displayed; the most common setting are:
    + `display: inline`	displays an element as an inline element (like `<span>`);
    + `display: block` displays an element as a block element (like `<p>`);
    + `display: inline-block`	displays an element as an inline-level block container; the inside of this block is formatted as block-level box, and the element itself is formatted as an inline-level box;
+ `float` float to left or right the element you are styling;
+ `border` is the style of the border of the element you are styling;
+ `border-radius` for rounding the border of the element you are styling;
+ `font`, `font-size`, `font-style` etc..., for setting the font of the element your are styling.

MaTiSSe.py has a very simple theme handling by means of which you can *inject* almost any valid css options into you theme element, only two remarks must be done:

+ the box model adopted by MaTiSSe.py is set to `border-box`, in particular into the main css theme is placed:
```css
*, *:after, *:before {
  -webkit-box-sizing: border-box;
  -moz-box-sizing: border-box;
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}     
```
this means that the size of each element is computed by the `width/height` values plus `padding` whereas `margin` is not considered;
+ the theme elements are, in general, converted to `div` elements.

This means that altering this defaults setting (e.g. manually modifing the main theme.css) can result in an unpredictable presentation output.

For styling your presentation useful resources can be [w3schools/css](http://www.w3schools.com/css/) and [w3schools/html](http://www.w3schools.com/html/).

#### MaTiSSe.py Universe (again)
I known, you have just seen the universe of MaTiSSe.py, this is just a recall... The customizable theme elements are:

* **presentation** with its own options, having:
    + one **canvas** with its own options over wich the slides are rendered:
    + N **slide**(s) with their own options; each slide has: 
      * *N_H* **headers**, with *N_H* being an arbitrary number; 
      * *N_F* **footers**, with *N_F* being an arbitrary number;
      * *N_L* left **sidebars**, with *N_L* being an arbitrary number;
      * *N_R* right **sidebars**, with *N_R* being an arbitrary number;
      * *1* main **content**.

![universe](examples/getting-started/images/matisse-universe-no_bg.png)

In the following we will see how to customize each element.

| Presentation-level Theme | Slide-Level Theme  |
|-------------|---------------------------------|
| [[About]]   | [[A Taste of MaTiSSe.py|Taste]] |

##### Presentation-level Theme

###### Canvas container, available options and their setting

Presently, the **canvas** container has only one default option:

+ `background`, default `radial-gradient(rgb(240, 240, 240), rgb(190, 190, 190))`.

Note that the canvas options are applied to the **body** html element. As a consequence it can be customized only at the beginning of the presentation for all slides: an eventual slide overriding theme cannot change the canvas options!

To set the canvas options use the following syntax:

```lua
---theme_canvas
background = #background_value
---endtheme_canvas
```

For more details on the css `background` options see [http://www.w3schools.com/css/css_background.asp](http://www.w3schools.com/css/css_background.asp).

The canvas of the getting started presentation is based is made by:

```lua
---theme_canvas
background = radial-gradient(rgb(240, 240, 240), rgb(110, 110, 110))
---endtheme_canvas
```

You can define other css options, however the background seems to be only with a sense for a canvas container.

Such a theme data can placed anywhere inside your markdown source, however it has sense to place it at the beginning, inside the presentation _preamble_, that is just a convention rather than a physical part of the markdown document.

For all themes definitions each option values cab be split using the symbol `&&` as line continuation:
```lua
---theme_canvas
background = radial-gradient(rgb(240, 240, 240), &&
                             rgb(110, 110, 110))
---endtheme_canvas
```

###### Headings and Custom Selector Themes

Besides the main presentation theme, you can set the default theme of headings (h1,h2,...,h6) and you can specify the theme of **custom selectors** for customizing special elements of the presentation that are not part of the main theme, e.g. the blocks of code. 

Notes that both headings and custom selectors can be re-defined by the slide overriding theme.

The **headings** themes, that are 6, have the following default _user_ options:

+ `width`;
+ `height`;
+ `background`, default `inherit`;
+ `border`, default `0`;
+ `border-radius`, default `0 0 0 0`;
+ `color`, default `black`;
+ `font`, default `inherit`;
+ `font-size`, default `[120%,140%,160%,180%,200%,220%]` for `[h6,h5,h4,h3,h2,h1]`;
+ `font-family`, default `Open Sans, Arial, sans-serif`;
+ `margin`, default `0`;
+ `padding`, default `0`;
+ `text-decoration`, default `inherit`;
+ `border-bottom`, default `inherit`.

The options are all standard `CSS` ones.

The headings `H1`, `H2` and `H3` are not available for standard use being MaTiSSe.py protected keywords; as a matter of facts, MaTiSSe.py uses these three headings for the definition of sections, subsections and slides respectively. To effectively use the first 3 headings you must use html syntax rather than markdown one.

To customize the options of **heading** n. N the syntax is the following

```lua
---theme_heading_N
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_heading_N
```
The heading options **must** be enclosed into the tags `---theme_heading_N` and  `---endtheme_heading_N` otherwise they will not considered.

Such a theme data can placed anywhere inside your markdown source, however it has sense to place it at the beginning, inside the presentation _preamble_, that is just a convention rather than a physical part of the markdown document.
 
The **custom** selector has the following default _user_ options:

+ `width          `;
+ `height         `;
+ `background     `, default `white  `;
+ `border         `, default `0      `;
+ `border-radius  `, default `0 0 0 0`;
+ `color          `, default `black  `;
+ `font           `;
+ `font-size      `, default `100%`;
+ `font-family    `, default `Open Sans, Arial, sans-serif`;
+ `display        `;
+ `margin         `;
+ `padding        `;
+ `text-decoration`;
+ `border-bottom  `;
+ `box-shadow     `;
+ `white-space    `;
+ `overflow-x     `, default `auto`;

The options are all standard `CSS` ones.

To customize a _custom_ selector the syntax is the following

```lua
---theme_selector_selname
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_selector_selname
```
The theme data **must** be enclosed into the tags `---theme_selector_selname` and  `---endtheme_selector_selname` otherwise they will not considered.

Such a theme data can placed anywhere inside your markdown source, however it has sense to place it at the beginning, inside the presentation _preamble_, that is just a convention rather than a physical part of the markdown document.

The selector has a particular behavior for selecting nested selectors. The **selname** indicate the **class** of css element to which the theme will be applied; you can also define nested class. Let us suppose we want customized the theme of blocks of code that are generally defined as a `code` tag inside a `pre` tag; our custom selector should look like:
```lua
---theme_selector_pre-code
display     = block
white-space = pre
font-family = monospace, monospace
---endtheme_selector_pre-code
```
the selector name, `pre-code` will be converted into the nested css tags selector `pre code {...}` doing the magic for you: the symbol `-` is used to select nested selectors like `pre code` one. Simple and elegant!

###### TOC Theme
Table of Contents, TOC, is a particular metadata and its handling is very different from any other metatada. Consequently TOC has its own special theme that can be customized by the following syntax:

```lua
 ---theme_toc
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_toc
```

As common for MaTiSSe.py the `option_name = option_value` pairs are valid css style options. Into the TOC it is possible to emphasize the current section/subsection/slide as it has been done for the getting started presentation. The syntax to define an emphasized current position into the TOC is:

```lua
---theme_section_emph_toc
option_name1 = option_value1
...
---endtheme_section_emph_toc

---theme_subsection_emph_toc
option_name1 = option_value1
...
---endtheme_subsection_emph_toc

---theme_slide_emph_toc
option_name1 = option_value1
...
---endtheme_slide_emph_toc
``` 

###### Box-like environments themes
To customize a *box-like* environments the syntax is the following

```lua
---theme_box
style   = style_options
caption = caption_options
content = content_options
---endtheme_box
```
where `style/caption/content_options` are valid css style.

Such a theme data can placed anywhere inside your markdown source, however it has sense to place it at the beginning, inside the presentation _preamble_, that is just a convention rather than a physical part of the markdown document.

For example the getting started presentation uses the following theme:

```lua
---theme_note
style   = display:inline-block;font-variant:small-caps;box-shadow: 7px 7px 5px rgba(200,200,200,0.3);border-radius:20px
caption = padding:0 2%;color:#4788B3;border-bottom:1px solid #4788B3;display:inline-block;
content = padding:0 2%;font-size:120%;
---endtheme_note 
```

###### Presentation-level Theme, an example

The getting started presentation uses the following theme definitions:

```lua
---theme_canvas
background = radial-gradient(rgb(240, 240, 240), rgb(110, 110, 110))
---endtheme_canvas

---theme_toc
font-variant = small-caps
---endtheme_toc

---theme_section_emph_toc
border        = 1px solid #4788B3
border-radius = 5px
---endtheme_section_emph_toc

---theme_subsection_emph_toc
border        = 1px solid #4788B3
border-radius = 5px
---endtheme_subsection_emph_toc 
---theme_figure
style   = font-variant:small-caps;text-align:center;
caption = font-size:80%;color:#4788B3;
---endtheme_figure

---theme_note
style   = display:inline-block;font-variant:small-caps;box-shadow: 7px 7px 5px rgba(200,200,200,0.3);border-radius:20px
caption = padding:0 2%;color:#4788B3;border-bottom:1px solid #4788B3;display:inline-block;
content = padding:0 2%;font-size:120%;
---endtheme_note 
```
 
##### Slide-level Theme

###### Slide container

The **slide** container has the following default _user_ options:

+ `width           `, default `900px`;
+ `height          `, default `700px`;
+ `background      `, default `white`;
+ `border          `, default `0`;
+ `border-radius   `, default `0 0 0 0`;
+ `color           `, default `black`;
+ `font            `;
+ `font-size       `, default `100%`;
+ `font-family     `, default `Open Sans, Arial, sans-serif`;
+ `slide-transition`, default `horizontal`;
+ `data-scale      `, default `1`;
+ `data-rotate     `, default `0`;
+ `data-rotate-x   `, default `0`;
+ `data-rotate-y   `, default `0`;
+ `data-rotate-z   `, default `0`;
+ `data-x          `, default `0`;
+ `data-y          `, default `0`;
+ `data-z          `, default `0`.
+ `data-offset     `, default `1`.

The most part of options are standard `CSS` options. However some exceptions are present. Before read about them, we discuss how set the slide options.

For all the slide containers the user can set any valid css style options, not only the default ones. To customize the options of **slide** container the syntax is the following:
```lua
---theme_slide_global
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_slide_global
```
The slide options **must** be enclosed into the tags `---theme_slide_global` and  `---endtheme_slide_global` otherwise they will not considered. Such a theme data can placed anywhere inside your markdown source, however it has sense to place it at the beginning inside the presentation _preamble_, that is just a convention rather than a physical part of the markdown document. 

The slide options of the getting started presentation is made by:
```lua
---theme_slide_global
width            = 900px
height           = 700px
border-radius    = 10px
background       = green
color            = rgb(102,102,102)
font-size        = 100%
slide-transition = horizontal
---endtheme_slide_global
```

Let us now discuss about some of the special options.

The **slide-transition** option set the transition effect between subsequent slides. Presently, the available values for this options are:

+ `horizontal`: the slides are placed into a horizontal raw from left-to-right direction; this the default setting;
+ `-horizontal`: the slides are placed into a horizontal raw from right-to-left direction;
+ `vertical`: the slides are placed into a vertical column from top-to-bottom direction;
+ `-vertical`: the slides are placed into a vertical column from bottom-to-top direction;
+ `diagonal`: the slides are placed into a diagonal line from top/left-to-bottom/right direction;
+ `-diagonal`: the slides are placed into a diagonal line from bottom/right-to-top/left direction;
+ `diagonal-x`: the slides are placed into a diagonal line from top/right-to-bottom/left direction;
+ `diagonal-y`: the slides are placed into a diagonal line from bottom/left-to-top/right direction;
+ `absolute`: the slides are placed exactly where indicated by `data-x`, `data-y` and `data-z` options.

The **absolute** transition mode has a practical use just for a _local-slide overriding theme_ that is the subject of a following subsection: if you set `slide-transition = absolute` in the preamble settings and you do **not** set the `data-x`, `data-y` and `data-z` values for each slide, **all** slides will be placed in the same point..., the canvas center!

The **data-scale** option set the scaling factor of the slides. By default it is set to `1`. This option has a practical use just for a _local-slide overriding theme_ that is the subject of a following subsection: changing its value in the preamble settings has no visual effect because all slides will be rendered with the same scaling factor. On the contrary, setting different scale for different slides using _local-slide overriding theme_ will produce a nice zooming effect.

###### Slide Header container

The *header* element is designed to render data in a _single row_ above the main content rather than wrap the content into multi-lines.

Header element has the following default _user_ options:

+ `display      `, default `block`;
+ `width        `, default `100%`;
+ `height       `, default `100%`, preferably expressed in percent _of the slide height_;
+ `padding      `, default `0`;
+ `font-size    `, default `100%`;
+ `font-family  `, default `Open Sans, Arial, sans-serif`;
+ `overflow     `, default `hidden`.
+ `metadata     `, a list of objects to be inserted, e.g. slide-title, presentation-title, presentation-logo,etc...;
+ `active       `, default `True`.

The most part of options are standard `CSS` options. The special thing is the `metadata` option that is discussed into the following.

Note that the `width` is automatically set to `100%` and should not be customized from users. To customize the options of header n. _N_ the syntax is the following
```lua
---theme_slide_header_N
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_slide_header_N
```
Each header is indicated by its own number: the numeration can be not strictly consecutive, e.g. you can start with header 2 instead of header 1. However, the insertion follows the number order, thus header 1, if present, is inserted **before** header 2. 

The header of the getting started presentation is made by
```lua
---theme_slide_header_1
height        = 6%
background    = #4788B3
color         = white
border-radius = 10px 10px 0 0
padding       = 1%
metadata      = [['slidetitle','font-variant:small-caps;font-size:180%;padding:2%'],&&
                 ['logo','float:right;height:90%;']]
---endtheme_slide_header_1
```

###### Slide Footer container

The *footer* element is designed to render data in a _single row_ below the main content rather than wrap the content into multi-lines.

Footer element has the following default _user_ options:

+ `display      `, default `block`;
+ `width        `, default `100%`;
+ `height       `, default `100%`, preferably expressed in percent _of the slide height_;
+ `padding      `, default `0`;
+ `font-size    `, default `100%`;
+ `font-family  `, default `Open Sans, Arial, sans-serif`;
+ `overflow     `, default `hidden`.
+ `metadata     `, a list of objects to be inserted, e.g. slide-title, presentation-title, presentation-logo,etc...;
+ `active       `, default `True`.

The most part of options are standard `CSS` options. The special thing is the `metadata` option that is discussed into the following.

Note that the `width` is automatically set to `100%` and should not be customized from users. To customize the options of footer n. _N_ the syntax is the following
```lua
---theme_slide_footer_N
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_slide_footer_N
```
Each footer is indicated by its own number: the numeration can be not strictly consecutive, e.g. you can start with footer 2 instead of footer 1. However, the insertion follows the number order, thus footer 1, if present, is inserted **before** footer 2. 

The footer of the getting started presentation is made by
```lua
---theme_slide_footer_1
height     = 6%
padding    = 1% 2%
background = #86B2CF
color      = white
metadata   = [['timer','controls;font-size:70%;font-variant:small-caps;float:right'],&&
              ['total_slides_number','float:right;padding:0 1%;'],                   &&
              ['|custom| of ','float:right;'],                                       &&
              ['slidenumber','float:right;padding:0 1%;'],                           &&
              ['|custom|slide ','float:right;']]
---endtheme_slide_footer_1
```

###### Slide Sidebar container

The *sidebar* element is designed to render data in a _single column_ aside, left or right, the main content.

Sidebar element has the following default _user_ options:

+ `display      `, default `block`;
+ `width        `, default `100%`, preferably expressed in percent _of the slide height_;
+ `height       `, default `100%`;
+ `padding      `, default `0`;
+ `font-size    `, default `100%`;
+ `font-family  `, default `Open Sans, Arial, sans-serif`;
+ `overflow     `, default `hidden`.
+ `metadata     `, a list of objects to be inserted, e.g. slide-title, presentation-title, presentation-logo,etc...;
+ `active       `, default `True`.

The most part of options are standard `CSS` options. The special thing is the `metadata` option that is discussed into the following.

Note that the `height` is automatically set to `100%` and should not be customized from users. To customize the options of sidebar n. _N_ the syntax is the following
```lua
---theme_slide_sidebar_N
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_slide_sidebar_N
```
Each sidebar is indicated by its own number: the numeration can be not strictly consecutive, e.g. you can start with sidebar 2 instead of sidebar 1. However, the insertion follows the number order and the left to right order, thus left sidebars are inserted before right one and sidebar 1, if present, is inserted **before** sidebar 2. 

The sidebar of the getting started presentation is made by
```lua
---theme_slide_sidebar_1
position      = R
width         = 20%
padding       = 1% 2%
background    = linear-gradient(#4788B3,#86B2CF)
color         = white
border-radius = 0
metadata      = [['title','font-weight:bold;font-variant:small-caps;font-size:105%;display:inline-block'],                                          &&
                 ['authors','font-variant:small-caps;font-size:90%;display:inline-block'],                                                          &&
                 ['affiliations','margin-top:4%;margin-bottom:10%;font-variant:small-caps;font-size:70%;white-space:pre-wrap;display:inline-block'],&&
                 ['toc','font-size:70%;',2]] 
---endtheme_slide_sidebar_1
```

### Slide Content container

The *content* element is designed to render the main slide contents.

Content element has the following default _user_ options:

+ `display      `, default `block`;
+ `width        `, default `100%`;
+ `height       `, default `100%`;
+ `padding      `, default `0`;
+ `font-size    `, default `100%`;
+ `font-family  `, default `Open Sans, Arial, sans-serif`;
+ `overflow     `, default `hidden`.

All are are standard `CSS` options.

Note that the `height` and `width` are automatically computed by MaTiSSe.py accordingly to the dimensions of headers, footers and sidebars, thus it has no sense for the user to set them. To customize the options of content the syntax is the following
```lua
---theme_slide_content
option_name1 = option_value1
option_name2 = option_value2
...
---endtheme_slide_content
```

The content of the getting started presentation is made by
```lua
---theme_slide_content
background    = white
color         = rgb(102,102,102)
padding       = 1%
---endtheme_slide_content
```

###### Slide-level Theme, an example

The getting started presentation uses the following theme definitions:

```lua
---theme_slide_global
width            = 900px
height           = 700px
border-radius    = 10px
background       = green
color            = rgb(102,102,102)
font-size        = 100%
slide-transition = horizontal
data-offset      = 200
---endtheme_slide_global

---theme_slide_content
background    = white
color         = rgb(102,102,102)
padding       = 1%
---endtheme_slide_content

---theme_slide_header_1
height        = 6%
padding       = 1% 2%
background    = #4788B3
color         = white
border-radius = 10px 10px 0 0
metadata      = [['slidetitle','font-variant:small-caps;font-size:150%;'],&&
                 ['logo','float:right;height:100%;']]
---endtheme_slide_header_1

---theme_slide_footer_1
height     = 6%
padding    = 1% 2%
background = #86B2CF
color      = white
metadata   = [['timer','controls;font-size:70%;font-variant:small-caps;float:right'],&&
              ['total_slides_number','float:right;padding:0 1%;'],                   &&
              ['|custom| of ','float:right;'],                                       &&
              ['slidenumber','float:right;padding:0 1%;'],                           &&
              ['|custom|slide ','float:right;']]
---endtheme_slide_footer_1

---theme_slide_sidebar_1
position      = R
width         = 20%
padding       = 1% 2%
background    = linear-gradient(#4788B3,#86B2CF)
color         = white
border-radius = 0
metadata      = [['title','font-weight:bold;font-variant:small-caps;font-size:105%;display:inline-block'],                                          &&
                 ['authors','font-variant:small-caps;font-size:90%;display:inline-block'],                                                          &&
                 ['affiliations','margin-top:4%;margin-bottom:10%;font-variant:small-caps;font-size:70%;white-space:pre-wrap;display:inline-block'],&&
                 ['toc','font-size:70%;',2]]
---endtheme_slide_sidebar_1
```                        
 
##### Metadata option

In the previous sections we learn that `metadata` can be used inside the theme definition. Considering a generic theme element, the syntax is the following:

```lua
metadata = [list_of_metadata]
```
where the *list_of_metadata* is the list of the metadata used into the theme element. Each metadata can be styled or it can inherit the style from its element container. For example:

```lua
metadata = ['slidetile', &&
           ['logo','float:right;']]
```
defines 2 metadata:

1. `'slidetitle'` that ha no special style;
2. `['logo','float:right;']` that has its own special style, i.e. `float:right`.

Therefore, to define a styled metadata use a list where the second element is the css style.

The `toc` metadata is a special case. If styled it can accept a third optional value:

```lua
metadata = [ ['toc','float:right;','2'] ]
```
This third optional value, `2`, indicates the TOC depth.
 
#### Slide-Overriding theme 

##### Changing the Slide Theme on-the-fly
A very nice MaTiSSe.py feature is the possibility to define a theme locally to each slide, the so called *slide overtheme*, and change the theme **on-the-fly**. The syntax is the following:

```lua
### Slide Title
---slide
any valid slide-level theme
---endslide 
```
just put the slide themes into a <code>---slide/---endslide</code> environment after the slide title and the slide will be rendered with its own theme. 

For example to change the slide transition and temporarily disable a sidebar you can use:

```lua
---slide

---theme_slide_global
slide-transition = diagonal
data-z           = -2000
data-scale       = 2
data-rotate      = 90
data-rotate-y    = 30
---endtheme_slide_global

---theme_slide_sidebar_1
active = False
---endtheme_slide_sidebar_1 

---endslide 
```                            

#### Theme Examples 

##### Sapienza
Sapienza is the first university of [http://www.uniroma1.it/](http://www.uniroma1.it/).

To mimic its presentation theme use:

```lua
---theme_slide_content
background = white
color      = rgb(102,102,102)
padding    = 1%
---endtheme_slide_content

---theme_slide_header_1
background = white
color      = #822433
metadata   = [['slidetitle','font-variant:small-caps;font-size:150%;']]
---endtheme_slide_header_1

---theme_slide_footer_1
height     = 3%
width      = 90%
float      = right
background = #822433
---endtheme_slide_footer_1

---theme_slide_footer_2
height     = 6%
padding    = 1% 2%
background = #822433
color      = white
metadata   = [['title','padding:0 1%;'],                           &&
              ['date','padding:0 1%;'],                            &&
              ['total_slides_number','float:right;padding:0 1%;'], &&
              ['|custom| of ','float:right;'],                     &&
              ['slidenumber','float:right;padding:0 1%;'],         &&
              ['|custom|slide ','float:right;']]
---endtheme_slide_footer_2
```

Note the definition of footer 1: it is used just to mimic the *step* layout of Sapienza footer. This one exceptional case where it is useful to manually set the footer width (that is generally left to the default 100% value).
 
##### Beamer Themes

MaTiSSe.py has been greatly inspired by LaTeX-Beamer class. 

MaTiSSe.py author has used LaTeX-Beamer for many years and truly loves it. 

LaTeX-Beamer is widely used in the scientific community. Therefore MaTiSSe.py *should* offer support for LaTeX-Beamer community. In particular the reproduction of LaTeX-Beamer themes should be as easy as possible. 

###### Bergen

The Bergen theme setting should be something similar to:

```lua
---theme_slide_content
padding = 1%
---endtheme_slide_content
 
---theme_slide_header_1
width      = 75%
height     = 10%
background = white
color      = black
float      = right
metadata   = [['slidetitle','font-size:150%;']]
---endtheme_slide_header_1 
 
---theme_slide_sidebar_1
position   = L
width      = 25%
background = #272586
color      = white
min-height = 100%
metadata   = [['toc','font-size:120%;text-align:right;line-height:500%;padding:30% 5%;float:right',1]]
---endtheme_slide_sidebar_1 
```

###### Madrid
The Madrid theme setting should be something similar to:

```lua
---theme_slide_content
padding = 1%
---endtheme_slide_content
 
---theme_slide_header_1
height     = 10%
background = #3333B3
metadata   = [['slidetitle','font-size:150%;']]
---endtheme_slide_header_1 

---theme_slide_footer_1
height     = 6%
background = #3333B3
padding    = 0
metadata   = [['authors_short','float:left;height:100%;width:20%;padding:1% 2%;background: #191959;'],       &&
              ['title','float:left;font-size:80%;height:100%;width:35%;padding:1% 2%;background: #262686;'], &&
              ['date','float:left;font-size:80%;height:100%;width:35%;padding:1% 2%;background: #3333B3;'],  &&
              ['total_slides_number','float:right;padding:0 1%;'],                                           &&
              ['|custom| / ','float:right;'],                                                                &&
              ['slidenumber','float:right;padding:0 1%;']]
---endtheme_slide_footer_1  
```
 
###### Antibes
The Antibes theme setting should be something similar to:

```lua
---theme_slide_content
padding = 1%
---endtheme_slide_content
 
---theme_slide_header_1
height     = 3%
background = black
color      = white
padding    = 1% 2%
metadata   = [['title','font-size:90%;']]
---endtheme_slide_header_1 

 ---theme_slide_header_2
height     = 3%
background = #191959
color      = white
padding    = 1% 4%
metadata   = [['|custom|&#208;','float:left;font-size:90%'],&&
              ['sectiontitle','font-size:90%;']]
---endtheme_slide_header_2

---theme_slide_header_3
height     = 3%
background = #262686
color      = white
padding    = 1% 6%
metadata   = [['|custom|&#208;','float:left;font-size:90%'],&&
              ['subsectiontitle','font-size:90%;']]
---endtheme_slide_header_3

 ---theme_slide_header_4
height     = 7%
background = #3333B2
color      = white
padding    = 1% 2%
metadata   = [['slidetitle','font-size:180%;']]
---endtheme_slide_header_4
``` 

###### Montpellier
The Montpellier theme setting should be something similar to:

```lua
---theme_slide_content
padding       = 1%
---endtheme_slide_content
 
---theme_slide_header_1
height        = 6%
background    = white
color         = black
padding       = 1% 2%
border-top    = 8px solid #9999D9
border-radius = 0
metadata      = [['title','font-size:90%;']]
---endtheme_slide_header_1 

---theme_slide_header_2
height     = 6%
background = white
color      = #9999D9
padding    = 1% 4%
metadata   = [['|custom|&#208;','float:left;font-size:90%'],&&
              ['sectiontitle','font-size:90%;']]
---endtheme_slide_header_2

---theme_slide_header_3
height        = 6%
background    = white
color         = #9999D9
padding       = 1% 6%
border-bottom = 8px solid #9999D9
metadata      = [['|custom|&#208;','float:left;font-size:90%'],&&
                 ['subsectiontitle','font-size:90%;']]
---endtheme_slide_header_3

---theme_slide_header_4
height     = 6%
background = white
color      = #9999D9
padding    = 1% 2%
metadata   = [['slidetitle','font-size:160%;']]
---endtheme_slide_header_4 
``` 
 
###### Berkeley
The Berkeley theme setting should be something similar to:

```lua
---theme_slide_header_1
height     = 10%
background = #3333B2
color      = white
padding    = 0
metadata   = [['|custom|.','float:left;height:100%;width:20%;color:#262686;background:#262686;'],&&
              ['slidetitle','float:left;padding:1% 2%;font-size:190%;']]
---endtheme_slide_header_1

---theme_slide_sidebar_1
position   = L
width      = 20%
padding    = 1% 2%
background = #3333B2
color      = white
metadata   = [['title','font-weight:bold;font-variant:small-caps;font-size:105%;display:inline-block'],                                          &&
              ['authors','font-variant:small-caps;font-size:90%;display:inline-block'],                                                          &&
              ['affiliations','margin-top:4%;margin-bottom:10%;font-variant:small-caps;font-size:70%;white-space:pre-wrap;display:inline-block'],&&
              ['toc','font-size:70%;',2]]
---endtheme_slide_sidebar_1 
``` 
 
