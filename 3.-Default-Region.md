## Default Region

As you may notice, when you work with plain `Date` object you are effectively working with a `DateInRegion` defined in a `Date.defaultRegion`; initially this a Region which has:

- `.timeZone` set as GMT (Greenwich Mean Time)
- `.locale` set as the default device's locale
- `.calendar` set as the default device's calendar

You can change `Date.defaultRegion` anytime (it's a global session variable) by using `Date.setDefaultRegion(:)` function.

Keep in mind you need to set it at startup of your application (so, for example, in an iOS app you may want to set it at `UIApplication`'s delegate `applicationDidFinishLaunching()` function.

***
#### Prev ‹ [Index](https://github.com/malcommac/SwiftDate/wiki)
#### Next › [DateInRegion & Region](https://github.com/malcommac/SwiftDate/wiki/2.-DateInRegion)