# Date/Time

* Three meta keys are used for handling date/time. Depending on whether the date/time spread could possibly spread timezones.
* Not all post types will use these.
* This is a standard format that may be built from. For example, portfolio projects may have `_project_start_date` and `_project_end_date`.

## All dates are within the same time zone

### Date

* Meta key: `_post_type_date`
* Meta value: `0000-00-00 00:00:00`

## Dates are spread over time zones.
If dates are spread over two or more time zones it's advised to use the UTC date/time and the UTC offset.

### Date UTC

* Meta key: `_post_type_date_utc`
* Meta value: `0000-00-00 00:00:00`

### UTC Offset

* Meta key: `_post_type_utc_offset`
* Meta value: `+-0`