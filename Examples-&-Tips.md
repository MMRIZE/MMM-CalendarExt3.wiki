- Hide default calendar module : Just remove `position` from the default calendar module config.
```js
// config/config.js 
{
  module: "calendar",
  // position: "top_left",
  config: {
...
```
- Remove week number: 
```css
/* css/custom.css */
.CX3 .cw {
  display: none;
}
```
- [[Multiliner title wrapping]]
- [[Set cell background instead of holiday event]]
- [[Compatible with randomBrainstormer/MMM-GoogleCalendar]]
- [[MMM-TelegramBot implementation]]
- [[MMM-GoogleTask implementation]]