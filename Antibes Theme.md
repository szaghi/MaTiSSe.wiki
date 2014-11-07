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
 
![](./images/antibes.png)
