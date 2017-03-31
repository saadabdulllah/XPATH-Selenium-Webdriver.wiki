## Basic XPATH Dynamic Syntax 
   
    /tagname[@attribute='Value']

XPath expression select nodes or list of nodes on the basis of attributes like ID , Name, Classname

    //input[@id='username']
    //div[@class='caption']
    //img[@name='tiger']

xpath functions: allow one to create complex conditions.
* position(): relative position of current document item.
* last(): number of total document items in context.
* node(): the node we're at in the tree.
* count(nodeset): how many things match a pattern.
* text(): //td[text()=‘UserID']
* contains(): 
* starts-with(): //label[starts-with(@id,'message’)]
*
xpath axes: qualify how to interpret a name.
* child: interpret names as children of current node.
* self:: - current node.
* parent:: - parent of current node.
* preceeding: Select all nodes that come before the current node as shown in the below screen.
* preceeding-sibling:: - siblings before current node.
* following-sibling:: - siblings after current node. : //*[@type='submit']//following-sibling::input
* descendant-or-self:: - current node or descendants.
* ancestor : Selects all ancestors (parent, grandparent, etc.) of the current node
* following:: //*[@type='text']//following::input  || //*[@type='text']//following::input[1]

XPath Operators
* or : //input[@type='submit' AND @name=‘btnLogin’]
* and : //*[@type='submit' OR @name=‘btnReset']
* +
* -






