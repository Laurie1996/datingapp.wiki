**Zoek een javascript cursus want wtf is dit dan** 

## ***Recursion function***

- Een call naar zichzelf
- End state/Condition
- Return status gebruiken
- lijkt op een for loop maar je kan er veel meer geavanceerde dingen mee doen

    Function recur(data, tries)  {
    if(tries === 10) {
    return data;
    
    }
    
    if(!data) {
    	data =[]
    
    }
    
    data.push(tries) 
    
    retun recur(data, tries+1); 

### **Exercise**

    ==== Gelijk aan 

Je hebt een html code en je wilt via een recursion function weten welk nummer in de node h1 heeft en hoeveel children of "spannetjes"  de body bevat. 

HTML:

    <h1>Heading with a <span>span</span> element.</h1>
    <p>A paragraph with <span>one</span>, <span>two</span>
      spans.</p>

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dd479426-59cc-4efc-a21c-08455d06b72e/Screenshot_2020-02-27_at_10.39.40.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dd479426-59cc-4efc-a21c-08455d06b72e/Screenshot_2020-02-27_at_10.39.40.png)

Antwoord volgt de leraar weet het zelf ook niet....

**Closure ** buiten de scope een variable aanmaken die bijhoudt wat er in de functie gebeurt 

De leraar weet het inmiddels doet het alleen nog steeds niet

    <h1>Heading with a <span>span</span> element.</h1>
    <p>A paragraph with <span>one</span>, <span>two</span>
      spans.</p>
    
    <script>
      function byTagName(node, tagName) {
        var nodes = [];
        
        checkTagName(node, tagName); 
        
        return nodes
        
        function checkTagName(node, TagName) {
          var currentTageName = node.nodeName;
        var currentTagNameLowerCase = currentTagName.toLowerCase();
        var children = node.children;
          
        if(currentTagNameLowerCase === tagName) {
            node.push(node);
        }
        
        if(children) {
          for(var index = 0; index < children.length- 1: index++) {
              checkTagName(children[index].tagName); 
           }
         }
        }
      }  
     
        
                        
      
      
    
      console.log(byTagName(document.body, "h1").length);
      // → 1
      console.log(byTagName(document.body, "span").length);
      // → 3
      let para = document.querySelector("p");
      console.log(byTagName(para, "span").length);
      // → 2
    </script>