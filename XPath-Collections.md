# Basic Relative XPATH Syntax 

XPath expression select nodes or list of nodes on the basis of attributes like ID , Name, Classname   

#### Using single attribute   
    /tagname[@attribute='Value']

### Example

    //input[@id='username']
    //div[@class='caption']
    //img[@name='tiger']

#### Using multiple attribute
    //tagname[@attribute1='value1'][@attribute2='value2']

### Example

    //a[@id=’usename’][@name=’name’] 
    //img[@src=''][@href=''][@title='']

---

# XPATH functions

XPATH functions allow one to create complex conditions.

### text()

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
         <p>First</p>
         <p>And another item.</p>
         <p>Last</p>
       </div>
     <div>

**xpath**

`.//*[@id='wiki-body']//p[text()='And another item.']`

Result: It will locate at **Middle** paragraph.

---

### contains()

The contain feature has an ability to find the element with partial text. 
__sometimes some attributes act as dynamic like here class attribute value is changing after header-search-23__
    
    <a class="header-search-23hk no-underline" href="/saadabdulllah/XPATH-Selenium-Webdriver/wiki/XPath-Collections/_edit">This repository</a>
    
    <a class="header-search-23wq no-underline" href="/saadabdulllah/XPATH-Selenium-Webdriver/wiki/XPath-Collections/_edit">This repository</a>
   
**xpath**

`.//*[contains(@class,'header-search-23')]`

---


### starts-with()

***

### ends-with(): 

***

### position() 
relative position of current document item.

     <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
         <p>1</p>
         <p>2</p>
       </div>
     <div>

**xpath**

`.//*[@id='wiki-body']//p[position()=2]`

Result: It will locate at paragraph 2

***

### last() 
number of total document items in context.

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
         <p>First</p>
         <p>Second</p>
         <p>Last</p>
       </div>
     <div>

**xpath**

`.//*[@id='wiki-body']//p[last()]`

Result: It will locate at **Last** paragraph.

***

# XPATH axes

### self::
current node.

***

### child:: 
interpret names as children of current node.

***

### parent::
parent of current node.

***

### preceding:: 
Select all nodes that come before the current node as shown in the below screen.

***

### preceding-sibling:: 
siblings before current node.

***

### following-sibling::
siblings after current node. 

***  

### descendant-or-self::
-current node or descendants.

***

### ancestor:: 
-Selects all ancestors (parent, grandparent, etc.) of the current node

***

### following:: 

    
//*[@type='text']//following::input  || //*[@type='text']//following::input[1]

***

# XPath Operators

### or

`//input[@type='submit' AND @name=‘btnLogin’]`

***

### and 

 //*[@type='submit' OR @name=‘btnReset']

***

### +

***

### -

***