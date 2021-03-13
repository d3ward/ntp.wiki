
# Code Fixer Tool

This is a nice tool used to help users fix their problems about ntp.<br>
Sometime bugs are around the corner, and solutions must be found.<br>
In this box can be pasted only javascript code that need to be executed after<br>
Here are a few nice script to execute :

### Add tiles
Create an array of elements as following<br>
`var tiles=[ { url:"https://www.amazon.it" , title:"Amazon", imgSrc:"https://logos.kiwibrowser.com/amazon.it"}];`

Then execute the f_attg() to each element<br>
`tiles.forEach(el => { f_attg(el); });`

The final script to execute will be <br>
`var tiles=[ { url:"https://www.amazon.it" , title:"Amazon", imgSrc:"https://logos.kiwibrowser.com/amazon.it"} ]; tiles.forEach(el => {f_attg(el);});`