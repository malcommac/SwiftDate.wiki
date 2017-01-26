## Welcome
SwiftDate is the perfect solution to work with Dates and TimeZone in Swift 3+; it's like `moment.js` for Swift.
With SwiftDate it's easier than ever to make operation with dates, manage timezone conversions and do everything you can image with dates and times.
In this guide you will learn more about all the features we have included in this library.
If you have doubts or you have the next killer feature we'll be more than happy to listen you; create a new PR or open a new issue and talk with us.

## Date in Cocoa/Cocoa Touch
### How to handle the concept behind absolute time
`Date` is the central class of the date and time handling in `Foundation` framework.
It encapsulates a moment in time that is internally stored as the number of seconds since `Jan 1, 2001 at 00:00 UTC`.
It is universal as such that it is the same moment everywhere around the world and beyond (at least until the new star date system become real).

You can see absolute time as the moment that someone in the USA has a telephone conversation with someone in Dubai; both have that conversation at the same moment (at the same absolute time) but the local time will be different due to time zones, different calendars and different alphabets or notation methods.

This is way `Foundation` also support `Calendar` objects: it allows us to deal with these different cases.

This important concept is the root of several problems for programmers when dealing with time conversions across time zones, calendars and locale: SwiftDate help us with it.


***
#### Prev ‹ [Index](https://github.com/malcommac/SwiftDate/wiki)
#### Next › DateInRegion: How to manage Date in a world region 