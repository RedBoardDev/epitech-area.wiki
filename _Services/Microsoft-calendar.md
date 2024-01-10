The Microsoft Calendar service allows you to connect your Microsoft calendar to HarmonieWeb. It works with an OAuth2 authentication.

This service provides 1 trigger and 1 action.

## Triggers

### New event created

This trigger is triggered when a new event is created on your calendar.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Calendar ID | Text | The calendar id to watch for new events |

## Actions

### Create an event

This action creates a new event on your calendar.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Event name | Text | The name of the event |
| Start date | Text | The start date of the event |
| End date | Date | The end date of the event |
