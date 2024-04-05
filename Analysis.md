# Project board

For our project, we use a backlog to maintain progress and have an overview on what everyone is using. 

Link to backlog: [Project Board Crossmarx - Backlog](https://github.com/users/KaanKalmi/projects/5/views/1)


# Conventions 

**Goal:**

_We want to create a tool that helps companies measure how their activities affect the Sustainable Development Goals (SDGs)._

**How it works:**

* Companies can indicate the impact per SDG on their stakeholders.
*The impact can be positive or negative.
* We use a scale of -5 (very negative) to +5 (very positive).
* The tool stores the scores in a database.

**Technical details:**

* We use clear and simple code.
* We follow the best practices for coding.
* We test the tool thoroughly.

# Progressive Enhancement

Progressive enhancement (PE) is a development approach in frontend coding that focuses on delivering a baseline user experience that works for everyone, regardless of their browser capabilities, and then progressively adds enhancements for users with more modern browsers.

## What I do for Progressive Enhancement

**Solid Foundation First**: I start by creating the core functionality and essential content using basic HTML. This ensures everyone, regardless of their browser version, can access and understand the website's main purpose.

**Add CSS after completing HTM**L: Once the basic structure is in place, I can add fancier features for users with more modern browsers. I use CSS to style the website and JavaScript to make it interactive. These features are like add-ons that enhance the experience but don't break the core functionality for those who can't access them.

**Clear Structure**: I use clear and meaningful HTML elements like headings (<h1>), paragraphs (<p>), and tables (<table>) to structure the content. This way, even without fancy styling, users can understand what's on the page.

**Graceful Degradation**:  I test the website in different browsers, including older ones. This ensures the core functionalities I built with basic HTML still work even if the browser can't handle the extra features.

**Thinking in Layers**:  Before adding something fancy with JavaScript, I consider if I can achieve the same result with just HTML and CSS. This keeps the website accessible for everyone.

**Smart Feature Deliver**y:  If I do use JavaScript, I check what the user's browser can handle. I only deliver features and enhancements that the browser supports.