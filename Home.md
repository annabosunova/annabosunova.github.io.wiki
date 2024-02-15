Welcome to the annabosunova.github.io wiki!  
Week 1.     
       - Learned about front-end and back-end web development and ideas.  
       - Learned about variety of web development tools and text editors.  
       - Set up the web development environment (in Visual Studio Code).  
       - Created a GitHub repository for a version control of the code.  

Week 2.  
       - Learned about html document structure, attributes and elements.  
       - Created personal webpage by utilizing the new knowledge of html.  

Week 3. 
       - Learned about CSS, syntax and rules. 
CSS can reference different HTML elements by: Tags, ID reference and a class reference.  
Colors use RGB values.  
Size use pixels, em (size of the font multiplied by a specified number em) or a percentage.  
Text can be aligned right,  left or center.  
Floats can be right or left.  
Vertical alignment must be top, middle or bottom.  
Fonts can be any specific font or family, fonts can be downloaded.  
Important to consider fixed layout or fluid layout for styling elements.  

There are three ways to apply CSS to HTML elements:  
Inline CSS: Used for single HTML element.  
Example: <p style="color:red;"> some text </p>. 
Internal CSS:  
External CSS:    

Week 4.  
       - Learned about Flexbox. 
display:flex; - creates two invisible axis main axis and cross axis,  
now items will be positioned on the main axis.  
By default main axis is set to be horizontal. 
To change that we can do the following:  
flex-direction: column; and now our items will be positioned vertical.  
flex-direction: row;  will make main axis horizontal again, but we don't have to specify that because its default.  
justify-content aligns items on the main axis:  
examples:  
justify-content: flex-start; aligns items in the beginning of the main axis. 
justify-content: flex-end; aligns items in the end of the main axis.  
justify-content: center; aligns items in middle of the main axis. 
justify-content: space-between; evenly distribute items along the main axis. 
justify-content: space-around; similar to space-between but now the edges also have space around.  
justify-content: space-evenly; evenly distributes space between all the items.  
  
To align items along the cross axis, align-items property is used.  
align-items: flex-start;
align-items: flex-end;
align-items: center;
align-items: baseline; aligns each item's baseline text. 
  
To allow items to go to the next line if they don't have enough space,  
flex-wrap: wrap; property is used. it is set to nowrap property by default.  
  
When flex-wrap property is set to wrap, we can align items along the cross-axis. 
align-content is used for this:  
align-content: flex-start; and etc.  
to create a gap between wrapped elements,  
property gap is used,  
for example: gap: 1em;  

CSS Unit Descriptions:  
px (Pixels): A single dot on a screen. Absolute unit.  
% (Percentage): Represents a percentage of the parent element's size.  
em (Relative to the font-size of the element): The font-size of the current element.  
rem (Relative to the font-size of the root element): The font-size of the root element (html).  
vw (Viewport width): Represents 1% of the viewport's width.  
vh (Viewport height): Represents 1% of the viewport's height.  
ch (Width of the "0" (zero) character in the element's font): The width of the "0" character in the element's font.  
ex (Height of the "x" character in the element's font): The height of the "x" character in the element's font.  
pt (Points, 1/72 of an inch): Commonly used in print media, equals 1/72 of an inch.  
cm (Centimeters): A metric unit of length equal to one hundredth of a meter.  
mm (Millimeters): A metric unit of length equal to one thousandth of a meter.  
in (Inches): A unit of length equal to 1/12 of a foot and 1/36 of a yard.  
fr (Fractional unit): Represents a fraction of the available space in the grid container.  

clamp(min, preferred, max) used to specify a value within the range. 