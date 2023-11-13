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
- [[Set cell background instead of holiday event]] (events from calendar dynamically)
- [[Another setting background by fixed calendar-date]] CSS Only (e.g. Christmas or birthday of Son)
- [[Compatible with randomBrainstormer/MMM-GoogleCalendar]]
- [[MMM-TelegramBot implementation]]
- [[MMM-GoogleTask implementation]]