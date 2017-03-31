## Operators and Special Characters

__XPath expressions are constructed using the operators and special characters shown in the following table.__

| Operators | Description|  
|:---------:|:--------------------------------------------------------------------------------------|
|/          |Child operator; selects immediate children.                                            |
|//         |Recursive descent; searches for the specified element at any depth.                    |
|.          |Indicates the current context.                                                         |
|..         |The parent of the current context node.                                                |
|*          |Wildcard; selects all elements regardless of the element name.                         |
|@          |Attribute; prefix for an attribute name.                                               |
|@*         |Attribute wildcard; selects all attributes regardless of name.                         |
|::         |Namespace separator; separates the namespace prefix from the element or attribute name.|
|( )        |Groups operations to explicitly establish precedence.                                  |
|[ ]        |Applies a filter pattern.                                                              |

<hr>

# Examples

#### Path Operators
    /div
    //div

#### Current node
    ./
#### Parent node
    ../

#### Attribute 
    //@id

#### Wildcard with attribute  
    ./*[@id='name']

#### Filter pattern 
    //*[@id='filter'][@title='contacts']


