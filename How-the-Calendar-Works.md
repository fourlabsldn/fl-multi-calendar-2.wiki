There are a couple classes which are pretty much self explanatory:
- MultiCalendar (Controller to manage all calendars)
- Calendar
- Day
- Event

The `MultiCalendar` class is instantiated by the x-div controller function. 

The order in which events appear is decided by a function that is not part of any of these classes. This function is called by calendar to arrange events for all the days being show. It adds a couple properties to the event configuration object to tell the `Event` class whether the event created is a placeholder or not and for how many days it should span.

## Multi-day events
Multi-day events are merely a normal event that overflows the `day` container towards the right. The way to make a multi-day event occupy space in adjacent days, is to recreate the multi-day event element in each of the days that it spans through and make these other events *placeholders*. A placeholder event is simply an event identical to the original but with `visibility: none`. This way it occupies space in the parent container, but is neither visible nor clickable.

### Multi-day events size
The size of multi-day events is calculated based on three things:
- The parent element's content width (that is, the space any chile element would have if it had `width: 100%`)
- Day element's side border width.
- Any side margin that the event element could have.

**Take this into consideration when changing event measures.**

In SASS the width is the following ($i represents the number of days throwgh which this event is spanning):
``` sass
    $content: $i * 100%;
    $borders: ($i - 1) * $border-size;
    $margins: ($i - 1) * 2 * $events-container-padding;
    $event-width: calc( #{$content} + #{$borders} + #{$margins});
``` 

### The different heights problem
**Multi-day elements have fixed height**, otherwise we could have layout problems like this:
![The different heights layout problem](https://raw.githubusercontent.com/fourlabsldn/fl-multi-calendar-2/master/docs/layout-problem.png)