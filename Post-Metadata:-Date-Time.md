# Date/Time

* Multiple meta keys are used for handling date/time. Depending on whether the date/time spread could possibly spread timezones.
* Not all post types will use these.
* This is a standard format that may be built from. For example, a post may have a `start_date` and `end_date` meta key derived from the standard `date` meta key.

## All dates are within the same time zone

### Date

* Meta key: `date`
* Meta format: `yyyy-mm-dd`

### Year

* Meta key: `year`
* Meta format: `yyyy`

### Time

* Meta key: `time`
* Meta format: `00:00:00`

### Datetime

* Meta key: `datetime`
* Meta format: `yyyy-mm-dd 00:00:00`

### Epoch
* Meta key: `datetime_epoch`
* Meta format: `0000000000`

## Dates are spread over time zones.

If dates are spread over two or more time zones it's advised to use the UTC date/time and the UTC offset.

### Datetime UTC

* Meta key: `datetime_utc`
* Meta format: `yyyy-mm-dd 00:00:00`

### Time UTC

* Meta key: `time_utc`
* Meta value: `00:00:00`

### UTC Offset

* Meta key: `utc_offset`
* Meta value: `+-0`