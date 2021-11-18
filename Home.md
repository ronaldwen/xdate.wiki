

<h2 id='Constructors'>Constructors</h2>

<dl>
<dt>
	new XDate()
</dt>
<dd>
	Creates a new XDate with the current date and time
</dd>
<dt>
	new XDate(xdate)
</dt>
<dd>
	Creates a copy of the given XDate
</dd>
<dt>
	new XDate(nativeDate)
</dt>
<dd>
	Creates a new XDate from a native
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date'>Date</a>
</dd>
<dt>
	new XDate(milliseconds)
</dt>
<dd>
	Creates a new XDate that is <code>milliseconds</code> since the UTC epoch.
</dd>
<dt>
	new XDate(year, month, <i>date, hours, minutes, seconds, milliseconds</i>)
</dt>
<dd>
	Creates a new XDate from the given values.
</dd>
<dt>
	new XDate(dateString)
</dt>
<dd>
	Read more about date-string <a href='#Parsing'>parsing</a>
</dd>
</dl>

With all the constructors, a final `utcMode` parameter can be appended as the last argument.
If `true`, the XDate will be in <a href='#UTC_Mode'>UTC&nbsp;Mode</a>.

The constuctors can be called without the `new` operator, as a function.



<h2 id='Getters'>Getters</h2>

<dl>
<dt>
	.getFullYear()</dt>
<dd>
	Returns the 4-digit year (ex: 2012)
</dd>
<dt>
	.getMonth()
</dt>
<dd>
	Returns the month of the year. (0-11)<br />
	Value is zero-index, meaning Jan=0, Feb=1, Mar=2, etc.
</dd>
<dt>
	.getWeek()
</dt>
<dd>
	Returns the
	<a href='http://en.wikipedia.org/wiki/ISO_week_date'>ISO week number</a>
	of the year. (1-53)
</dd>
<dt>
	.getDate()
</dt>
<dd>
	Returns the date of the month. (1-31)
</dd>
<dt>
	.getDay()
</dt>
<dd>
	Returns the day-of-week as a number. (0-6)<br />
	Sun=0, Mon=1, Tue=2, etc.
</dd>
<dt>
	.getHours()
</dt>
<dd>
	Returns the hour of the day. (0-23)
</dd>
<dt>
	.getMinutes()
</dt>
<dd>
	Returns the minute of the hour. (0-59)
</dd>
<dt>
	.getSeconds()
</dt>
<dd>
	Returns the second of the minute. (0-59)
</dd>
<dt>
	.getMilliseconds()
</dt>
<dd>
	Returns the millisecond of the second. (0-999)
</dd>
<dt>
	.getTime()
</dt>
<dd>
	Returns the number of milliseconds since the epoch.
</dd>
<dt>
	.valueOf()
</dt>
<dd>
	Returns the number of milliseconds since the epoch. Identical to <code>getTime</code>.
</dd>
</dl>



<h2 id='Setters'>Setters</h2>

<dl>
<dt>
	.setFullYear(year, <i>preventOverflow</i>)
</dt>
<dd>
	<code>year</code> is a 4-digit year
</dd>
<dt>
	.setMonth(month, <i>preventOverflow</i>)
</dt>
<dd>
	<code>month</code> is zero-indexed, meaning Jan=0, Feb=1, Mar=2, etc.
</dd>
<dt>
	.setWeek(week, <i>year</i>)
</dt>
<dd>
	<p>
	Moves the xdate to the Monday of the given week with time 00:00:00.
	The week is represented by a given
	<a href='http://en.wikipedia.org/wiki/ISO_week_date'>ISO week number</a>
	and an optional <code>year</code>.
	If <code>year</code> is omitted, the xdate's year with be used.
	</p>
</dd>
<dt>
	.setDate(date)
</dt>
<dd>
	Sets the date of the month. (1-31)
</dd>
<dt>
	.setHours(hours)
</dt>
<dd>
	Sets the hour of the day. (0-23)
</dd>
<dt>
	.setMinutes(minutes)
</dt>
<dd>
	Sets the minute of the hour. (0-59)
</dd>
<dt>
	.setSeconds(seconds)
</dt>
<dd>
	Sets the second of the minute. (0-59)
</dd>
<dt>
	.setMilliseconds(milliseconds)
</dt>
<dd>
	Sets the millisecond of the second. (0-999)
</dd>
<dt>
	.setTime(milliseconds)
</dt>
<dd>
	Sets the number of milliseconds since the epoch.
</dd>
</dl>

Setting `preventOverflow` to `true` prevents a date from "overflowing" into the next month.
Example:

```js
d = new XDate(2011, 7, 31); // August 31
d.setMonth(8); // September
d.toString(); // October 1st!!! because there are only 30 says in September

// let's try this with preventOverflow...
d = new XDate(2011, 7, 31); // August 31
d.setMonth(8, true); // September
d.toString(); // September 30!
```

Setting `preventOverflow` to `true` guarantees the date will be in desired month.
It is optional and defaults to `false`.



<h2 id='Adding'>Adding</h2>

The following methods add or subtract time from the XDate:

<dl>
<dt>
	.addYears(years, <i>preventOverflow</i>)
</dt>
<dt>
	.addMonths(months, <i>preventOverflow</i>)
</dt>
<dt>
	.addWeeks(weeks)
</dt>
<dt>
	.addDays(days)
</dt>
<dt>
	.addHours(hours)
</dt>
<dt>
	.addMinutes(minutes)
</dt>
<dt>
	.addSeconds(seconds)
</dt>
<dt>
	.addMilliseconds(milliseconds)
</dt>
</dl>

If a value is negative, subtraction will occur. Values may be floating-point numbers.

Please note, these methods directly modify the object. Use [clone](#clone) if you need a copy.



<h2 id='Diffing'>Diffing</h2>

The following methods return the amount of time that must be added to the XDate in order to arrive at `otherDate`.

<dl>
<dt>
	.diffYears(otherDate)
</dt>
<dt>
	.diffMonths(otherDate)
</dt>
<dt>
	.diffWeeks(otherDate)
</dt>
<dt>
	.diffDays(otherDate)
</dt>
<dt>
	.diffHours(otherDate)
</dt>
<dt>
	.diffMinutes(otherDate)
</dt>
<dt>
	.diffSeconds(otherDate)
</dt>
<dt>
	.diffMilliseconds(otherDate)
</dt>
</dl>

*otherDate* can be an XDate, a native Date, a milliseconds time, or a date-string.

The results will be positive or negative depending on the ordering of the dates:

```js
var thanksgiving = new XDate(2011, 10, 24);
var christmas = new XDate(2011, 11, 25);
thanksgiving.diffDays(christmas); // 31
christmas.diffDays(thanksgiving); // -31
```
	
Also, the result can potentially be a floating-point number:

```js
var jan2011 = new XDate(2011, 0, 1);
var jul2012 = new XDate(2012, 6, 1);
jan2011.diffYears(jul2012); // 1.5
```

You'll have to do the rounding or flooring yourself.



<h2 id='Parsing'>Parsing</h2>

Date-strings must either be in [ISO8601 format](http://en.wikipedia.org/wiki/ISO_8601)
or [IETF format](http://tools.ietf.org/html/rfc3339) (like "Mon Sep 05 2011 12:30:00 GMT-0700 (PDT)")

ISO8601 is the preferred format. Examples:

- `"2011-09-05"`
- `"2011-09-05T12:30:00"`
- `"2011-09-05T12:30:00-07:00"`
- `"2011-09-05T12:30:00Z"`

Advanced: [extending the parser](https://gist.github.com/1221373)



<h2 id='Formatting'>Formatting</h2>

<dl>
<dt>
	.toString(<i>formatString, settings</i>)
</dt>
<dd>
	If <code>formatString</code> is not specified, a browser-produced IETF string will be returned.
	<code>settings</code> can be a name of an available locale or an object that overrides the default locale's settings.
</dd>
<dt>
	.toUTCString(<i>formatString, settings</i>)
</dt>
<dd>
	Same as <code>toString</code> but gets its values from the UTC version of the date.
	As a result, "Z" will be displayed as the timezone.
</dd>
<dt>
	.toISOString()
</dt>
<dd>
	Returns an ISO8601 string that has been normalized to UTC. Will have a "Z" timezone indicator.
	See the native Date's specs for
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/toISOString'>toISOString</a>.
</dd>
<dt>
	.toDateString()
</dt>
<dd>
	Same as native Date's
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/toDateString'>toDateString</a>
</dd>
<dt>
	.toTimeString()
</dt>
<dd>
	Same as native Date's
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/toTimeString'>toTimeString</a>
</dd>
<dt>
	.toLocaleString()
</dt>
<dd>
	Same as native Date's
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/toLocaleString'>toLocaleString</a>
</dd>
<dt>
	.toLocaleDateString()
</dt>
<dd>
	Same as native Date's
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/toLocaleDateString'>toLocaleDateString</a>
</dd>
<dt>
	.toLocaleTimeString()
</dt>
<dd>
	Same as native Date's
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/toLocaleTimeString'>toLocaleTimeString</a>
</dd>
</dl>

A `formatString` can contain any of the following tokens:

<table>
<tr><th> fff    </th><td> milliseconds, 3-digits </td></tr>
<tr><th> s      </th><td> seconds </td></tr>
<tr><th> ss     </th><td> seconds, 2-digits </td></tr>
<tr><th> m      </th><td> minutes </td></tr>
<tr><th> mm     </th><td> minutes, 2-digits </td></tr>
<tr><th> h      </th><td> hours, 12-hour clock </td></tr>
<tr><th> hh     </th><td> hours, 12-hour clock, 2-digits </td></tr>
<tr><th> H      </th><td> hours, 24-hour clock </td></tr>
<tr><th> HH     </th><td> hours, 24-hour clock, 2-digits </td></tr>
<tr><th> d      </th><td> date number </td></tr>
<tr><th> dd     </th><td> date number, 2-digits </td></tr>
<tr><th> ddd    </th><td> day name, 3-characters (like "Sun") </td></tr>
<tr><th> dddd   </th><td> day name, full (like "Sunday") </td></tr>
<tr><th> M      </th><td> month number (Jan=1, Feb=2, etc) </td></tr>
<tr><th> MM     </th><td> month number, 2-digits </td></tr>
<tr><th> MMM    </th><td> month name, 3-characters (like "Jan") </td></tr>
<tr><th> MMMM   </th><td> month name, full (like "January") </td></tr>
<tr><th> yy     </th><td> year, 2-digits </td></tr>
<tr><th> yyyy   </th><td> year, 4-digits </td></tr>
<tr><th> t      </th><td> a/p </td></tr>
<tr><th> tt     </th><td> am/pm </td></tr>
<tr><th> T      </th><td> A/P </td></tr>
<tr><th> TT     </th><td> AM/PM </td></tr>
<tr><th> z      </th><td> timezone offset hour (like "-7") or "Z" </td></tr>
<tr><th> zz     </th><td> timezone offset hour, 2-digits (like "-07") or "Z" </td></tr>
<tr><th> zzz    </th><td> timezone offset hour, 2-digits, and minutes (like "-07:00") or "Z" </td></tr>
<tr><th> w      </th><td> ISO week number </td></tr>
<tr><th> ww     </th><td> ISO week number, 2 digits </td></tr>
<tr><th> S      </th><td> day-of-week ordinal (like "st", "nd", "rd") </td></tr>
<tr><th> i      </th><td> ISO8601 format, <b>without</b> a timezone indicator </td></tr>
<tr><th> u      </th><td> ISO8601 format, <b>with</b> a timezone indicator </td></tr>
</table>

Example:

```js
var d = new XDate(2012, 5, 8);
d.toString("MMM d, yyyy"); // "Jun 8, 2012"
d.toString("i");           // "2012-06-08T00:00:00"
d.toString("u");           // "2012-06-08T00:00:00-07:00"
```

If you want to have literal text in your formatString, enclose it in single quotes:

```js
var d = new XDate(2012, 5, 8);
d.toString("'the month is' MMMM"); // "the month is June"
```

A literal single quote is represented by two consecutive single quotes.

If you want to output text only if certain values are non-zero, enclose your tokens in parenthesis:

```js
new XDate(2011, 0, 1, 6, 0).toString('M/d/yy h(:mm)TT'); // "1/1/11 6AM"
new XDate(2011, 0, 1, 6, 30).toString('M/d/yy h(:mm)TT'); // "1/1/11 6:30AM"
```

Advanced:

- [changing locale](https://gist.github.com/1221376)
- [extending the formatter](https://gist.github.com/1221379)



<h2 id='UTC_Methods'>UTC Methods</h2>

The following methods are similar to previously mentioned methods but operate on the UTC values of the date:

<dl>
<dt>.getUTCFullYear()</dt>
<dt>.getUTCMonth()</dt>
<dt>.getUTCWeek()</dt>
<dt>.getUTCDate()</dt>
<dt>.getUTCDay()</dt>
<dt>.getUTCHours()</dt>
<dt>.getUTCMinutes()</dt>
<dt>.getUTCSeconds()</dt>
<dt>.getUTCMilliseconds()</dt>
<dt>.setUTCFullYear(year)</dt>
<dt>.setUTCMonth(month)</dt>
<dt>.setUTCWeek(week, <i>year</i>)</dt>
<dt>.setUTCDate(date)</dt>
<dt>.setUTCHours(hours)</dt>
<dt>.setUTCMinutes(minutes)</dt>
<dt>.setUTCSeconds(seconds)</dt>
<dt>.setUTCMilliseconds(milliseconds)</dt>
</dl>



<h2 id='UTC_Mode'>UTC Mode</h2>

Just like a native Date, an XDate is represented by its number of milliseconds since the epoch.
Also like a native Date, methods like `getDate` and `getHours` are dependant upon the client computer's timezone.

However, you can remove this reliance on the client computer's timezone and make a UTC date, a date without a timezone.
A date in UTC-mode will have all of its "get" methods identical to its "getUTC" methods and
won't experience any daylight-savings time.

A `true` argument can be appended to any of the <a href='#Constructors'>constructors</a> to make an XDate
in UTC-mode:

```js

d = new XDate(true); // the current date, in UTC-mode
d.toString(); // "Mon, 24 Oct 2011 08:42:08 GMT"

d = new XDate(2012, 5, 8, true); // values will be interpreted as UTC
d.toString(); // "Fri, 08 Jun 2012 00:00:00 GMT"

d = new XDate('2012-06-08', true); // ambiguous timezone, so will be parsed as UTC
d.toString(); // "Fri, 08 Jun 2012 00:00:00 GMT"

```

Here are methods that relate to UTC-mode:

<dl>
<dt>
	.getUTCMode()
</dt>
<dd>
	Returns <code>true</code> if the date is in UTC-mode and <code>false</code> otherwise
</dd>
<dt>
	.setUTCMode(utcMode, <i>doCoercion</i>)
</dt>
<dd>
	<code>utcMode</code> must be either <code>true</code> or <code>false</code>.
	If the optional <code>doCoercion</code> parameters is set to <code>true</code>, the underlying millisecond time
	of the date will be coerced in such a way that methods like <code>getDate</code> and <code>getHours</code> will
	have the same values before and after the conversion.
</dd>
<dt>
	.getTimezoneOffset()
</dt>
<dd>
	Returns the number of minutes from UTC, just like the native Date's
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/getTimezoneOffset'>getTimezoneOffset</a>.
	However, if the XDate is in UTC-mode, <code>0</code> will be returned.
</dd>
</dl>

Please note, these methods directly modify the object. Use [clone](#clone) if you need a copy.



<h2 id='Utilities'>Utilities</h2>

<dl>
<dt id='clone'>
	.clone()
</dt>
<dd>
	returns a copy of the XDate
</dd>
<dt>
	.clearTime()
</dt>
<dd>
	sets the hours, minutes, seconds, and milliseconds to zero
</dd>
<dt>
	.valid()
</dt>
<dd>
	return <code>true</code> if the XDate is a valid date, <code>false</code> otherwise
</dd>
<dt>
	.toDate()
</dt>
<dd>
	Returns a conversion to a native
	<a href='https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date'>Date</a>
</dd>
</dl>
  
The following utilities are members of the XDate class and are not associated with a specific XDate instance:

<dl>
<dt>
	XDate.getDaysInMonth(year, month)
</dt>
<dd>
	Returns the number of days in the given month
</dd>
<dt>
	XDate.parse(dateString)
</dt>
<dd>
	Parses a date-string and returns milliseconds since the epoch.
	You'll probably want to use <code>new XDate(dateString)</code> instead.
</dd>
<dt>
	XDate.now()
</dt>
<dd>
	Returns the current date, as milliseconds since the epoch.
	You'll probably want to use <code>new XDate()</code> instead.
</dd>
<dt>
	XDate.today()
</dt>
<dd>
	Returns the current date with time cleared, as an XDate object
</dd>
<dt>
	XDate.UTC(year, month, <i>date, hours, minutes, seconds, milliseconds</i>)
</dt>
<dd>
	Returns a milliseconds time since the epoch for the given UTC date
</dd>
</dl>



<h2 id='Chaining'>Chaining</h2>

Many of XDate's methods return a reference to the same XDate object. This allows you to "chain"
operations together and makes for more concise code:

```js
d1 = new XDate();
d2 = d1.clone()
       .setUTCMode(true)
       .setDate(1)
       .addMonths(1)
       .addYears(2);
```



<h2 id='Inconsistencies'>Inconsistencies with Native Date</h2>

XDate attempts to be "backwards-compatible" with the native Date object.
However, there are two small departures that were made:

If you've never noticed, a native Date object returns it's millisecond value every time there is a "set" method.
This is not very helpful. In the same situations, an XDate will return a reference to itself to allow for chaining.
This is much more useful, but does not match the way the native Date works.

Also, when a native Date is concatenated with a string (with the <code>+</code> operator), the object will produce a date-string.
However, this behavior was impossible to emulate with XDate, so please always explicitly use `toString` before
concatenating with a string:

```js
var nativeDate = new Date();
alert("my date: " + nativeDate); // "my date: Mon Sep 05 2011 13:12:23 GMT-0700 (PDT)"

var xdate = new XDate();
alert("my date: " + xdate); // "my date: 1315253543319"  <-- probably not what you wanted!
alert("my date: " + xdate.toString()); // "my date: Mon Sep 05 2011 13:12:23 GMT-0700 (PDT)"
```



<h2 id='Deprecated'>Deprecated</h2>

The following methods are available, but please don't use them:

<dl>
<dt>.getYear()</dt>
<dt>.setYear(twoDigitYear)</dt>
</dl>

