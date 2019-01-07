# Adding Session

## Adding Session From Main Screen

1. Click green `Start Session` button.
2. In the pop-up window enter optional session note.
3. Click green `Confirm` button.

## Adding Session From Menu

1. Click `Add Session` link in the Top Menu or green `Add Session` button in the History section or Calendar section.
2. Enter Year of the session (current year is prefilled).
3. Select Month of the session from the dropdown list (current month is preselected).
4. Select Day of the session from the dropdown list (current day is preselected).
5. Select Start Hour of the session from the dropdown list (current hour is preselected).
6. Select Start Minute of the session from the dropdown list (closest current 5-minute interval is preselected).
7. If you want to add already ended session select End Hour of the session from the dropdown list.
8. If you want to add already ended session select End Minute of the session from the dropdown list (leave empty for default `0`).
9. Enter optional session Note (notes are visible to Admins).
10. Click blue `Save` button.

### Validation rules

- Year must be `integer` greater than `2017`.
- Month, Day, Hour, and Minute must be a value from provided dropdown list.
- Day must exist in selected Month.
- Start time must be earlier than End time.
- Session must not overlap another already ended session.