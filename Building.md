# Interactions and Designs

## Checkbox
For my interactive design, I have used checkboxes to select the given SDGs from our database. This is why this is also a forEach function. After setting up my HTML, I used CSS to create an active state - A :checked inside a label input. 

A checkbox can be very hard to work with, as it will appear right under an image (or in this case an SDG). I used a Grid inside a Flexbox, so the checkbox will stay in the middle of the SDG and the images (SDGs) would stay inside a nice row and can move whenever the screen gets smaller. This way it's also really accessible, instead of making the checkbox transparent or disappear completely within a display block. Yay!

[HTML Structure - Checkbox](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/views/index.ejs#L18C1-L26C19)

[CSS Structure - Checkbox](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/public/style.css#L87C1-L90C38)

[CSS Flex and Grid - Checkbox](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/public/style.css#L62C1-L76C2)


## Counter
To give my checkboxes a counter on how many are checked, I used a simple span with ID. I used an ID to make my JS a bit more easier to use. (My opinion) The Javascript I implemented, is an event listener that changes whenever a checkbox is checked or unchecked. This will change the value of the counter. 1 to 10 (should be 17, I know)

[HTML Structure - Counter](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/views/index.ejs#L15C1-L16C42)

[JavaScript Structure - Counter](https://github.com/smolgeorgie/the-web-is-for-everyone-interactive-functionality/blob/5f0d5135c1b7261e11e37317d40b78c1a375d214/public/script.js#L1C1-L13C4)