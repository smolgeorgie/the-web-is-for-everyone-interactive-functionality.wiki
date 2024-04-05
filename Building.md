# Interactions and Designs

## Checkbox
For my interactive design, I have used checkboxes to select the given SDGs from our database. This is why this is also a forEach function. After setting up my HTML, I used CSS to create an active state - A :checked inside a label input. 

[HTML Structure - Checkbox](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/views/index.ejs#L18C1-L26C19)

[CSS Structure - Checkbox](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/public/style.css#L87C1-L90C38)


## Counter
To give my checkboxes a counter on how many are checked, I used a simple span with ID. I used an ID to make my JS a bit more easier to use. (My opinion) The Javascript I implemented, is an event listener that changes whenever a checkbox is checked or unchecked. This will change the value of the counter. 1 to 10 (should be 17, I know)

[HTML Structure - Counter](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/views/index.ejs#L15C1-L16C42)

[JavaScript Structure - Counter](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/public/script.js#L1C1-L13C4)