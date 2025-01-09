A date/time value is simply a string containing a date/time in a specific format.

There are up to four components to a date/time value:

| Component | Format | Usage | Example |
| --- | --- | --- | --- |
| Date | YYYY-MM-DD | Mandatory | 2012-05-27 |
| Time | 'T'HH:MM:SS | Optional | T10:45:67 |
| Microseconds | .UUUUUU | Optional, time must be present | .123456 |
| Timezone | [+/-]HHMM | Optional | +1030 (10 hours 30 minutes ahead of UTC) |

Examples:

```
'2015-01-30' # 30th January, 2015
```
```
'2015-01-30T16:30:57' # 57 seconds after half past 4 in the afternoon
```
```
'2015-01-30T16:30:57.489763' # 57.489763 seconds after half past 4 in the afternoon
```
```
'2015-01-30+1200' # 30th January, 2015, 12 hours ahead of UTC
```
```
'2015-01-30T16:30:57-0330' # 57 seconds after half past 4 in the afternoon, 3 and a half hours behind UTC
```
```
'2015-01-30T16:30:57.489763+2300' # 57.489763 seconds after half past 4 in the afternoon, 23 hours ahead of UTC
```