- `skip` of event Object property ([Example](https://github.com/MMRIZE/MMM-CalendarExt3/wiki/Set-cell-background-instead-of-holiday-event))
- `skipPassedEventToday` of config
- eventTime color in multiday event
- `more`, `morePopover` feature.
- Global object check. (For compatible with not browser environment)
- Support `iconify`
- auto-detect `firstDayOfWeek` and `minimalDaysOfNewYear`


## Using Iconify
Even though `fontawesome` is the default icon framework of MM, there are many needs of `iconify`. And I prefer it to font-awesome. Now you can use iconify icons by config value `useIconify: true`
```js
// In your calendar module config
defaultSymbolClassName: '', // <-- Important to identify iconify properly.
calendars: [
  {
    color: "red",
    symbol: "flag:us-4x3",
    url: "https://ics.calendarlabs.com/76/mm3137/US_Holidays.ics?foo"
  },
  {
    color: "red",
    symbol: "fa fa-fw fa-flag", // <-- Important when you want to use font-awesome also together.
    url: "https://ics.calendarlabs.com/76/mm3137/US_Holidays.ics?bar"
  },
],
```
![image](https://github.com/MMRIZE/MMM-CalendarExt3/assets/1720610/6b46cf68-a04b-4733-aab6-a14404543e73)


**WARNING** 
To use `iconify`, you should set `defaultSymbolClassName: '',` in your default calendar module. Usually, it is enough when you hide the original default calendar module to use with CX3. But if you want to use font-awesome icons together, you should add font-awesome classnames (e.g `fa`, `fas`, ...) by yourself.

### displaying startTime and endTime in multi-day event.
a Fullday event doesn't need startTime and endTime. And there is not enough place to show endTime for a single-day event. But for multi-day events, There would be enough space to display the endTime of the last day of the period. And it would be convenient. The position where the endTime would be displayed will be near the event's last day.

<img width="713" alt="image" src="https://github.com/MMRIZE/MMM-CalendarExt3/assets/1720610/8bbb76df-dc17-463a-b4f2-08ab5a4e986e">

If you don't want to show it, add this to your `css/custom.css`
```css
.CX3 .event.multiday:not(.continueToNextWeek) .headline .endTime {
  display: none;
}
```
