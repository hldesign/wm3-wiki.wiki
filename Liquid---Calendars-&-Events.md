## Calendar archive ##

Template hierarchy:

* `events.archive.tpl`
* `events.{:calendar_url}.archive.tpl`

The url for calendar archive is `/c/:calendar_url(?date=2013-06)`

To loop threw all existing calendars for the current locale we use:

```liquid
{% for calendar in calendars.all %}
  <p>{{ calendar.name }}</p>
{% endfor %}
```

To fetch a specific calendars we call the calendar url:
```liquid
{% assign my_cal = calendars.my_cal %}
{{ my_cal.name }}
```

We can also use the array syntax: `calendars['my_cal']`.

### Monthly Archive

To loop through available monthly archives

```liquid
{% for archive in calendars.monthly_archive %}
   <a href="{{ archive.url }}">{{ archive.month }} {{ archive.year }}</a>
{% endfor %}
```

Get events in archive
```liquid
{% for event in archive.events.3 %}
   {{ event.title }}
{% endfor %}
```

### Exporting Calendars

WM3 events can now be exported. It can be downloaded as an .ics file (iCalendar) or the link itself can be used if the user calendar application supports calendars by url, for example google calendar supports and it will periodically synchronise the events.

To get the url, use the following liquid methods:

```liquid
<p>{{ calendars.ics_url }}</p>       # events from all calendars
<p>{{ calendars.name.ics_url }}</p>  # events from calendar with that name
```

## Events ##

Template hierarchy:

* `events.single.tpl`
* `events.{:calendar_url}.single.tpl`

The url for single events is `/c/:calendar_url/e/:id`

**Calendar events -** To fetch all events that belongs to a calendar use:

```liquid
<h2>{% assign my_cal = calendars.my_cal %}</h2>
{{ my_cal.name }}
{% for event in my_cal.events.20 %}
  <p>{{ event.title }}</p>
{% endfor %}
```
**Ongoing events -** To only fetch ongoing events use:

```liquid
{% for event in my_cal.ongoing_events.10 %}
  <p>{{ event.title }}</p>
{% endfor %}
```
**Upcoming events -** To only fetch upcoming events use:

```liquid
{% for event in my_cal.upcoming_events.10 %}
  <p>{{ event.title }}</p>
{% endfor %}
```

**Ongoing and upcoming events -** To fetch ongoing and upcoming events use:

```liquid
{% for event in my_cal.ongoing_and_upcoming_events.10 %}
  <p>{{ event.title }}</p>
{% endfor %}
```

**All events -** To fetch Events from all calendars, use the same syntax as in the previous examples but replace 'my_cal' with 'calendars'. For example:

```liquid
{% for event in calendars.ongoing_and_upcoming_events.10 %}
  <p>{{ event.title }}</p>
{% endfor %}
```

To fetch events using an offset:
```liquid
{% assign limit = 10 %}
{% assign offset = 5 %}
{% capture variables %}{{limit}}_{{offset}}{% endcapture %}
{% for event in calendar.ongoing_and_upcoming_events[variables] %}
  ....
{% endfor  %}

```
### Event Attributes: ###

Below is a list with all the attributes we can use with an event object:

```
event.id
event.title
event.url
event.start_at
event.end_at
event.preview
event.description
event.external_url
event.external_url?            # Is external url present?
event.location_name
event.location_name?           # Is location name present?
event.location_address
event.location_address?        # Is location address present?
event.location_lat
event.location_lng
event.show_end_at              # Returns true if event has both start and end date and they are
                               # not in the same day. Returns false otherwise.
event.tags                     # Return the event tags.
```

The following will return the calendar for that specific event:
```
event.calendar
```
The returned calendar object is the same as `calendars.calendar_name`, thus calendar attributes and methods can be used. For example:
```
calendar.name
calendar.events
calendar.ongoing_events
calendar.upcoming_events
calendar.ongoing_and_upcoming_events
calendar.monthly_archive
```

### Event Methods: ###

Below is a list with all the methods we can use with an event object:

```
event.show_end_at  # Returns true if event has both start and end date and they are not in the same day.
```

## Calendars & Events - Advanced ##

### General ###

**Filter by calendars -** When retrieving events directly from the calendars drop, you are able to filter them by calendar urls.
`only_cal1_cal2` will allow you to retrieve events that belong to either 'cal1' or 'cal2'.
`except_cal1_cal2` will allow you to retrieve events that do not belong to 'cal1' and 'cal2'.
For example:

```liquid
{% for event in calendars.events.only_cal1.10 %}
  <div>{{ event.title }}</div>
{% endfor %}
```

**Group by month days -** Events can be grouped by days of the month, at the moment only events from the current month are available directly. Grouping events by month days will return an array with _DateItems_ liquid object for all the days of the month. This is used in an horizontal calendar. For example:

```liquid
{% for date in calendars.events.group_by_month_days %}
  <div>{{ date.day }}</div>
  {% for event in date.items %}
    <div>{{ event.title }}</div>
  {% endfor %}
{% endfor %}
```

**Group by month weeks -** Events can be grouped by weeks of the month, at the moment only events from the current month are available directly. Grouping events by month weeks will return an array of weeks. Each week has an array with _DateItems_ liquid object for all the days of the week. This is used in an horizontal calendar. For example:

```liquid
<table>
{% for week_days in calendars.events.group_by_month_weeks %}
  <tr class="week">
    {% for date in week_days %}
      <td class="day">
        <div class="number">{{ date.day }}</div>
        <ul class="events">
          {% for event in date.items %}
            <li>{{ event.title }}</li>
          {% endfor %}
        </ul>
      </td>
    {% endfor %}
  </tr>
{% endfor %}
</table>
```

**Notes:**
* If a request url has the parameter 'calendar_date', the calendar date will default to its value.
* 'Group by month weeks' will contain weeks starting from the first week of the month, to the last week. Week will include other month days if applicable.

**DateItems -** Each date has the following methods:
```liquid
date.day               # day of the month
date.date              # date attribute
date.today?            # if the date is today
date.items_empty?      # is items empty?
date.empty?            # shorter method for 'items_empty?'
date.items             # in this case the events starting in that date
date.different_month?  # date does NOT belong to selected month?
date.selected_month?   # date belongs to selected month?
```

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
<a href="{{ calendar_back_path }}" data-calendar-target="_wrapping_html_selector_">Previous</a>
<a href="{{ calendar_next_path }}" data-calendar-target="_wrapping_html_selector_">Next</a>
```

There are some important steps here:
* Navigation button must have `data-calendar-target` attribute to work and its value must be a valid selector, using the previous example, it should be `data-calendar-target="#calendar-container"`
* The content of data-calendar-target will be replaced by a newly generated calendar template with the chosen month.
* `calendar_back_path` and `calendar_next_path` are generated based on the current calendar template and the selected date. Next is date + 1 month and previous is date - 1 month.