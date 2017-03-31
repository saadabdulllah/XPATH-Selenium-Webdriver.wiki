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






