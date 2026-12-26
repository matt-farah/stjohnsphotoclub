# Google Calendar setup

1. Create a dedicated club Google account and a calendar (Settings, Add calendar, Create new calendar).
2. Calendar settings, Access permissions: tick "Make available to public".
3. Under "Integrate calendar", copy the Calendar ID.
4. Put it in `_config.yml` as `google_calendar_id` and set `google_calendar_timezone`.

The calendar page embeds the Google iframe, with "Add to Google Calendar" and iCal links.

Later options: FullCalendar.js reading the public iCal feed or Google Calendar API (restrict the API key to the domain) for custom styling; or an agenda list rendered at build time.
