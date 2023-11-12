```js
eventTransformer: (ev) => {
  if (ev.calendarName === 'US Holiday') ev.skip = true
  return ev
},
manipulateDateCell: (cellDom, events) => {
  if (Array.isArray(events) && events.some(e => e.calendarName === 'US Holiday')) {
    cellDom.style.backgroundColor = "rgb(255 0 0 / 20%)"
  }
},
```

![image](https://github.com/MMRIZE/MMM-CalendarExt3/assets/1720610/86a88c64-280e-4c17-926d-db92b7de6bc6)
