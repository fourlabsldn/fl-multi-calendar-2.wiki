## Changing Event Elements
Take a look at [how multi-day element widths are calculated](How-the-Calendar-Works#multi-day-events-size)

Keep in mind that multi-day elements must have fixed height otherwise elements can suffer from a layout problem where we have two adjacent multi-day events of different heights where the second is taller than the second. The problem occurs when there is a multi-day element that spans through the division between the other two events and is displayed below them. In this case the second, taller, element will cover the element below.

## Adding callbacks
There is already a callbacks element that is passed from `MultiCalendar` all the way down to the `Event` class. Just add the callback to this element and add the logic you want in the appropriate place.
