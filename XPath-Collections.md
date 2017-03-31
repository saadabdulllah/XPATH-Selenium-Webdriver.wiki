## Basic Relative XPATH Syntax 
   
    /tagname[@attribute='Value']

XPath expression select nodes or list of nodes on the basis of attributes like ID , Name, Classname

    //input[@id='username']
    //div[@class='caption']
    //img[@name='tiger']

## XPATH functions

XPATH functions allow one to create complex conditions.

> position(): relative position of current document item.


> last(): number of total document items in context.

> text(): 

> contains(): 

> starts-with():

> ends-with(): 

***

## XPATH axes

> self:: - current node.


> child:: interpret names as children of current node.

> parent:: - parent of current node.

> preceding:: Select all nodes that come before the current node as shown in the below screen.

> preceding-sibling:: - siblings before current node.

    following-sibling:: - siblings after current node. 
    //*[@type='submit']//following-sibling::input

> descendant-or-self:: - current node or descendants.

> ancestor:: Selects all ancestors (parent, grandparent, etc.) of the current node

> following:: 
    //*[@type='text']//following::input  || //*[@type='text']//following::input[1]

XPath Operators

> or : 

    //input[@type='submit' AND @name=‘btnLogin’]

> and : 

    //*[@type='submit' OR @name=‘btnReset']

> +

> -






<div class="topbar">
<div class="topbar-inner">
<div class="container-fluid">
<a class="brand" href="http://www.freeformatter.com">FreeFormatter.com</a>
<ul class="nav">
<li>
<a href="https://www.freeformatter.com">HTTPS</a>
</li>
<li>
<a href="mailto:freeformatter@gmail.com">Q & A</a>
</li>
<li>
<a href="mailto:freeformatter@gmail.com">Contact</a>
</li>
</ul>
<div class="social" style="float:right;">
<div class="fb-like fb_iframe_widget" data-href="http://www.freeformatter.com" data-send="false" data-layout="button_count" data-width="50" data-show-faces="true" data-font="arial" fb-xfbml-state="rendered" fb-iframe-plugin-query="app_id=&container_width=116&font=arial&href=http%3A%2F%2Fwww.freeformatter.com%2F&layout=button_count&locale=en_US&sdk=joey&send=false&show_faces=true&width=50">
<span style="vertical-align: bottom; width: 77px; height: 20px;">
<iframe class="" name="fdadd8951b238" allowtransparency="true" allowfullscreen="true" scrolling="no" title="fb:like Facebook Social Plugin" style="border: medium none; visibility: visible; width: 77px; height: 20px;" src="https://www.facebook.com/plugins/like.php?app_id=&channel=http%3A%2F%2Fstaticxx.facebook.com%2Fconnect%2Fxd_arbiter%2Fr%2F1FegrZjPbq3.js%3Fversion%3D42%23cb%3Df28dce01f4b3204%26domain%3Dwww.freeformatter.com%26origin%3Dhttp%253A%252F%252Fwww.freeformatter.com%252Ff18c8eb75b34ecc%26relation%3Dparent.parent&container_width=116&font=arial&href=http%3A%2F%2Fwww.freeformatter.com%2F&layout=button_count&locale=en_US&sdk=joey&send=false&show_faces=true&width=50" frameborder="0" width="50px" height="1000px"/>
</span>
</div>
<!-- Place this tag where you want the +1 button to render -->
<div style="float: left; padding: 8px 5px 5px;">
</div>
</div>
</div>
</div>