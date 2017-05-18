# Basic Relative XPATH Syntax 

XPath expression select nodes or list of nodes on the basis of attributes like ID , Name, Classname   

#### Using single attribute   
    /tagname[@attribute='Value']

#### Example

    //input[@id='username']
    //div[@class='caption']
    //img[@name='tiger']

#### Using multiple attribute
    //tagname[@attribute1='value1'][@attribute2='value2']

#### Example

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
__sometimes some attributes act as dynamic like here class attribute value is changing after header1-search-23__
    
    <a class="header1-search-23hk no-underline" href="/saadabdulllah/XPATH-Selenium-Webdriver/wiki/XPath-Collections/_edit">This repository</a>
    
    <a class="header2-search-23wq no-underline" href="/saadabdulllah/XPATH-Selenium-Webdriver/wiki/XPath-Collections/_edit">This repository</a>
   
**xpath**

`.//a[contains(@class,'-search-23')]`

Result: It will locate both elements. 

---


### starts-with()
starts-with function finds the element whose attribute value changes on refresh or any operation on the webpage.
This function grab the attribute of a tag that starts with something. It is very useful for those tags that dynamically changing. 

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
         <ul>
          <li id="message_11">First</li>
          <li id="message_12">2nd</li>
          <li id="message_13">3rd</li>
          <li id="message_14">Last</li>
       </ul>
     <div>

**xpath**

`//li[starts-with(@id,'message_')]`

Result: It will locate all li tags.

***

### ends-with()

Similar as starts-with(), the function ends-with() behave same. Only difference is, instated of looks from the 1st, it looks form the **Last.**  

### NOTE : ends-with() function only works in XPATH 2.0. ~ends-with() will not work in Xpath version 1.0.~
Solution for this is by use **contains() function.**

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
         <ul>
          <li id="mid_11_message">First</li>
          <li id="mid_12_message">2nd</li>
          <li id="mid_13_message">3rd</li>
          <li id="mid_14_message">Last</li>
       </ul>
     <div>

**xpath**

`//li[ends-with(@id,'_message')]`

Result: It will locate all li tags.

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

#### Another way to locate the position by using [] operator. 

`.//*[@id='wiki-body']//p[2]`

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

### substring()

`https://msdn.microsoft.com/en-us/library/ms256115(v=vs.110).aspx`

Returns the substring of the first argument starting at the position specified in the second argument and the length specified in the third argument.

    string substring(string, number, number?)

    The following examples illustrate unusual cases.
    substring("12345", 1.5, 2.6) returns "234"
    substring("12345", 0, 3) returns "12"
    substring("12345", 0 div 0, 3) returns ""
    substring("12345", 1, 0 div 0) returns ""
    substring("12345", -42, 1 div 0) returns "12345"
    substring("12345", -1 div 0, 1 div 0) returns ""]


### exists()


### matches()


### count()

# XPATH axes

### self::
current node.

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
         <ul>
          <li id="mid_11_message">First</li>
          <li id="mid_12_message">2nd</li>
          <li id="mid_13_message">3rd</li>
          <li id="mid_14_message">Last</li>
       </ul>
     <div>

**xpath**

`.//div[@id='wiki-body']//li[2]/self::li`

Result: It will locate current node. 
**Another way to do it, just using the dot(.) operator**

***

### child:: 
interpret names as children of current node.

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">First</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`.//div[@id='wiki-body']//ul/child::li`

Result: It will locate all li nodes. 

***

### parent::
parent of current node.

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">First</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`.//div[@id='wiki-body']//li[4]/parent::ul`

Result: It will locate all ul, parent node of li. 
**Another way to locate parent by using double dot(..) operator.**

***

### preceding:: 
Select all nodes that come before the current node as shown in the below.

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
     <div class="markdown-body_one">
          <ul>
              <li id="mid_11_message">First</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>       
     <div class="markdown-body_two">
          <ul>
              <li id="mid_11_message">First</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">~Last~</li>
         </ul>
       </div>
    </div> 

**xpath**

`.//*[@id='wiki-body_two']//li[4]/preceding::li`

Result: It will locate all li, except last li node form `<div class="markdown-body_two">` . 

***

### preceding-sibling:: 
siblings before current node.

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">First</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`.//*[@id='wiki-body_two']//li[4]/preceding::li`

Result: It will locate all li, except last li node form `<div class="markdown-body_two">` . 


***

### following-sibling::
siblings after current node. 

     <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">~First~</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`.//ul/child::li[@id='mid_11_message']/following-sibling::li`

Result: It will locate all li, except fisrt li node form/


***  

### ancestor:: 
-Selects all ancestors (parent, grandparent, etc.) of the current node

     <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">~First~</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`.//ul/child::li[@id='mid_13_message']/ancestor::div[1]`

Result: It will locate all first ancestor.

***

### following:: 
It will locate all the following or next nodes from the current node.

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">~First~</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`//li[@id='mid_12_message']/following::li`

Result: It will locate last two li.

#### more example

`//type='text']//following::input`

 `//*[@type='text']//following::input[1]`

***

# XPath Operators

### and
Using and to verify precisely  

    //input[@type='submit' AND @name=‘btnLogin’]

***

### or 
Using or to verify precisely  

    //*[@type='submit' OR @name=‘btnReset']

***

### +

     <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">**First**</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`//li//following-sibling::li[position()=2+1]`

Result: The xpath will locate at last li.
***

### -

    <div id="wiki-body" class="wiki-body gollum-markdown-content instapaper_body">
       <div class="markdown-body">
          <ul>
              <li id="mid_11_message">**First**</li>
              <li id="mid_12_message">2nd</li>
              <li id="mid_13_message">3rd</li>
              <li id="mid_14_message">Last</li>
         </ul>
       </div>
    </div> 

**xpath**

`//li[last()-3]`

Result: It will locate at first li. 

***