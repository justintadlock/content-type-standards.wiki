# Date/Time

* Multiple meta keys are used for handling date/time. Depending on whether the date/time spread could possibly spread timezones.
* Not all post types will use these.
* This is a standard format that may be built from. For example, portfolio projects may have `_project_start_date` and `_project_end_date`.
* `{$post_type}` should be replaced with the name of the post type.

## All dates are within the same time zone

### Date

* Meta key: `_{$post_type}_date`
* Meta format: `yyyy-mm-dd`

### Year

* Meta key: `_{$post_type}_year`
* Meta format: `yyyy`

### Time

* Meta key: `_{$post_type}_time`
* Meta format: `00:00:00`

### Datetime

* Meta key: `_{$post_type}_datetime`
* Meta format: `yyyy-mm-dd 00:00:00`

### Epoch
* Meta key: `_{$post_type}_datetime_epoch`
* Meta format: `0000000000`

## Dates are spread over time zones.

If dates are spread over two or more time zones it's advised to use the UTC date/time and the UTC offset.

### Datetime UTC

* Meta key: `_{$post_type}_datetime_utc`
* Meta format: `yyyy-mm-dd 00:00:00`

### Time UTC

* Meta key: `_{$post_type}_time_utc`
* Meta value: `00:00:00`

### UTC Offset

* Meta key: `_{$post_type}_utc_offset`
* Meta value: `+-0`