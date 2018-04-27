## Calendar archive ##

### Attributes: ###

Below is a list with all the attributes we can use with an archive object:

```liquid
1. archive.events   # returns an events object
2. archive.month
3. archive.url
4. archive.count    # returns the amount of events in the archive
```

Template hierarchy:

* `events.archive.tpl`
* `events.{:calendar_url}.archive.tpl`

The url for calendar archive is `/c/:calendar_url(?date=2013-06)`

See [Event snippets](Liquid-Event-Snippets) for examples of how to use the events in the archive object.

## Calendars ##

### Attributes: ###

Below is a list with all the attributes we can use with a calendars object:

```liquid
1.  calendars.all                           # returns an array of calendar drops
2.  calendars.calendar_url                  # returns a single calendar drop
3.  calendars['calendar_url']               # returns a single calendar drop
4.  calendars.now                           # returns formated DateTime.now
5.  calendars.today                         # returns formated Date.today
6.  calendars.events                        # returns an events object
7.  calendars.ongoing_events                # returns an events object with 'ongoing' filter
8.  calendars.upcoming_events               # returns an events object with 'upcoming' filter
9.  calendars.ongoing_and_upcoming_events
10. calendars.monthly_archive               # returns a calendar arhive drop)
11. calendars.ics_url                       # url to be used with synchronization of other calendar services)
```

See [Calendars snippets](Liquid-Calendars-Snippets)

## Events ##

### EventsDrop Attributes: ###
Below is a list with all the attributes we can use with an events object:

```liquid
group_by_week_days     # Returns an array of DateItemsDrop representing the days of the week
group_by_month_days    # Returns an array of DateItemsDrop representing the days of the month
group_by_month_weeks   # Returns an array of weeks with an array of DateItemsDrop representing the days of the week
date                   # If present, returns the date specified in the request, otherwise returns today
datetime               # datetime representation of date
start_at_desc          # Orders the events by start_at DESC and returns self an events object
include_tags_tag1      # Returns events that have any of the specified tag(s)
exclude_tags_tag2      # Returns events that do not have any of the specified tag(s)
only_calendarurl       # Returns events that belong to any of the specified calendars
except_calendarurl     # Returns events that do not belong to any of the specified calendars
```

### EventDrop attributes: ###

Below is a list with all the attributes we can use with an event object:

```liquid
1.  event.id
2.  event.title
3.  event.url
4.  event.start_at
5.  event.end_at
6.  event.preview
7.  event.description
8.  event.external_url
9.  event.external_url?           # Is external url present?
10. event.location_name
11. event.location_name?          # Is location name present?
12. event.location_address
13. event.location_address?       # Is location address present?
14. event.location_lat
15. event.location_lng
16. event.show_end_at             # Returns true if event has both start and end date and they are
                                  # not in the same day. Returns false otherwise.
18. event.tags                    # Return the event tags in a Drop.
19. event.calendar                # Returns the calendar drop that belongs to the event
20. event.show_end_at             # Returns true if event has both start and end date and they are not in the same day.
```

Template hierarchy:

* `events.single.tpl`
* `events.{:calendar_url}.single.tpl`

The url for single events is `/c/:calendar_url/e/:id`

See [Event snippets](Liquid-Event-Snippets)

## Calendar ##

### Attributes: ###

Below is a list of the attributes we can use with a calendar object

```liquid
calendar.name
calendar.events
calendar.ongoing_events
calendar.upcoming_events
calendar.ongoing_and_upcoming_events
calendar.monthly_archive
```

See [Calendars snippets](Liquid-Calendars-Snippets)

### Calendar templates ###

To include a calendar template, use the following:
```liquid
<div id="calendar-container">
  {% graphic_calendar 'calendar_template_name' %}
</div>
```
It is important to specify a selector, in this example an id, in the wrapping html element if you plan on using pagination.

Calendar templates have access to standard liquid methods.

To create navigation buttons use the following:
```liquid
By month:
<a href="{{ calendar_back_path }}" data-calendar-target="_wrapping_html_selector_">Previous</a>
<a href="{{ calendar_next_path }}" data-calendar-target="_wrapping_html_selector_">Next</a>

By week:
<a href="{{ calendar_week_back_path }}" data-calendar-target="_wrapping_html_selector_">Previous</a>
<a href="{{ calendar_week_next_path }}" data-calendar-target="_wrapping_html_selector_">Next</a>
```

There are some important steps here:
* Navigation button must have `data-calendar-target` attribute to work and its value must be a valid selector, using the previous example, it should be `data-calendar-target="#calendar-container"`
* The content of data-calendar-target will be replaced by a newly generated calendar template with the chosen month.
* `calendar_back_path` and `calendar_next_path` are generated based on the current calendar template and the selected date. Next is date + 1 month and previous is date - 1 month.

### Other endpoints ###

Calendars are also exposed as ics, rss and csv .

#### RSS ####

By default the rss representation of the calendar shows twenty events ordered by starting time descending.

There are also three filters that can be added as parameters to the endpoint.


| Option                | Meaning                                                           |
| --------------------- | ----------------------------------------------------------------- |
| upcoming              | Show only events that haven't started.                            |
| ongoing               | Show only events that have started and haven't ended.             |
| ongoing_and_upcoming  | Show only upcoming and ongoing events; events that haven't ended. |
