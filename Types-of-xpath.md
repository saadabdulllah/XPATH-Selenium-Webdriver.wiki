## Types of XPATH

There are two types of XPath:
* Absolute XPath
* Relative XPath

### Absolute XPath
Avdulate path  is the direct way to find the element. 

The **disadvantage** of the absolute XPath is that if there are any changes made in the path of the element then that XPath gets failed.

####Absolute XPath Systax: 

    html/body/div[1]/section/div[1]/div/div/div/div[1]/div/div/div/div/div[3]/div[1]/div/h4[1]/b

<hr>

### Relative Xpath:

Relative Xpath the path starts from the middle of the HTML DOM structure. It starts with the double forward slash (//), which means it can search the element anywhere in the web page.

It starts from the middle of the HTML DOM structure and no need to write long xpath. 

####Relative XPath Syntax: 

    //*[@id='menu_bar']//*[text()='Testing']