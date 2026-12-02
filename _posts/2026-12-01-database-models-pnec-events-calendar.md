---
layout: post
title: "Database Models — PNEC Events Calendar"
description: "How the PNEC Events calendar applies the December 1 CSP lesson with SQLAlchemy, Flask, and OCS UI Builder."
categories: [CSP, Capstone]
permalink: /csp/database-models-pnec-events-calendar/
---

PNEC’s Events hub lets residents browse a monthly calendar and upcoming events. An administrator can create, edit, cancel, or delete a listing. The December 1 lesson explains the behavior underneath the calendar. Changing a Python object affects that object immediately. Committing through SQLAlchemy is what lets another request retrieve the change after a refresh. [CSP Database Models lesson](https://pages.opencodingsociety.com/csp/database-models/)

![Desktop Events calendar with a synthetic event and the upcoming list]({{ '/images/pnec-events/desktop-calendar.png' | relative_url }})

## The database model

The SQLAlchemy class is `Event`, and its table is `events`. One row represents one event. The start is still stored in the original `date` column to preserve existing records and clients. The model and API also expose it as `start_datetime`.

| Column | SQLAlchemy type | Required or default |
| --- | --- | --- |
| `id` | Integer | Required, generated primary key |
| `title` | String(200) | Required, with nonblank text |
| `description` | Text | Optional, with an API limit of 10,000 characters |
| `date` | DateTime | Required start time |
| `end_datetime` | DateTime | Optional, later than the start when supplied |
| `location` | String(200) | Optional |
| `image_url` | String(500) | Optional legacy metadata |
| `category` | String(32) | Required, defaults to `community` |
| `status` | String(16) | Required, defaults to `scheduled` |
| `created_by` | Integer | Foreign key to `users.id`. New API writes use the authenticated admin’s ID. The column allows NULL for legacy records. |
| `created_at` | DateTime | Required UTC creation timestamp supplied by SQLAlchemy |
| `updated_at` | DateTime | UTC write timestamp supplied by SQLAlchemy. Nullable for older application writers. |

Event start and end use Pacific Time. Creation and update timestamps use UTC. The additive migration adds four columns, preserves existing event IDs, and backfills the update timestamp from the stored creation timestamp. Linked media retain their optional `media_posts.event_id` relationship during migration. [Model source](https://github.com/samanviy17-crypto/pnec-backend-review/blob/feature/events-calendar/app/models/event.py) · [Migration](https://github.com/samanviy17-crypto/pnec-backend-review/blob/feature/events-calendar/migrations/versions/0002_events_calendar.py)

## CRUD requests

| Operation | Request | Result |
| --- | --- | --- |
| Create | `POST /api/events` | Admin creates a row and receives HTTP 201. |
| Read | `GET /api/events/<id>` | Returns one event or HTTP 404. |
| Read filtered lists | `GET /api/events` or `GET /api/events/calendar?month=1&year=2027` | Returns upcoming events or the selected month. Both accept `category` and `status`. |
| Update | `PATCH /api/events/<id>` | Admin edits supplied fields or sets `status` to `cancelled`. |
| Delete | `DELETE /api/events/<id>` | Admin removes the event. Gallery items are preserved with their optional event link cleared. |

The API checks authorization for each write. The frontend editor uses the same request paths and reloads the resulting data after changes. [Flask routes](https://github.com/samanviy17-crypto/pnec-backend-review/blob/feature/events-calendar/app/routes/events.py)

## Three homework hacks in the capstone

### 1. Persist status changes

The prediction was that the Popcorn starter would display `handled` for the object and `new` for the table. The original runner printed those two values because the starter assigns the attribute without executing and committing an update.

PNEC validates status before making the change. Its allowed statuses are `scheduled` and `cancelled`. The shared `update` method validates the event and commits the transaction. An invalid status returns HTTP 400 and leaves the existing row intact.

```python
def update_status(self, status):
    if status not in self.STATUSES:
        raise ValueError('Invalid event status')
    return self.update({'status': status})
```

### 2. Read by ID and filter

`find` reads a single primary key. `all_by` adds a condition only for each supplied filter. SQLAlchemy binds the values. The month query uses date overlap, so an event that begins before midnight on the last day of one month and ends the next day can appear in both months.

```python
@classmethod
def find(cls, event_id):
    return db.session.get(cls, event_id)

# Inside all_by()
if category is not None:
    query = query.filter_by(category=category)
if status is not None:
    query = query.filter_by(status=status)
```

### 3. Create and delete safely

Creation validates the event before committing. The delete operation clears optional gallery links and removes the event in one transaction. A failed commit rolls back the write. The test suite forces a transaction failure and checks that the event and its media link survive a failed deletion.

```python
# Inside Event.create()
try:
    self.validate()
    db.session.add(self)
    db.session.commit()
except (SQLAlchemyError, ValueError):
    db.session.rollback()
    raise
```

The lesson’s three local runners passed **7/7**, **7/7**, and **6/6** using their original test sections. The project verification below is separate. This post records no personal MCQ score.

![Administrator creation form using a synthetic event]({{ '/images/pnec-events/creation-form.png' | relative_url }})

## OCS UI Builder and Grammar

The hub imports a native `ocs-ui-page` document through Jekyll’s `site.data`, following the Preparedness Journey, Assessment, and Household Plan. The JSON controls the title, calendar and list arrangement, event card field order, category labels, and form order and labels. The hosted Builder has a Class Calendar for OCS course data. For PNEC, the shared OCS Grammar provides the layout and form styling while the local calendar controller calls Flask.

The live site uses `ocs__split` and `ocs__card` for panel layout, `ocs__field`, `ocs__label`, and `ocs__input` for fields, and `ocs__btn` for the controls. An editable JSON document goes from the Builder to Jekyll. Live event data flows from the `events` table to Flask and then to the browser. [Native Builder export](https://github.com/samanviy17-crypto/pnec-frontend-review/blob/feature/events-calendar/_data/pnec_events.json) · [Liquid adapter](https://github.com/samanviy17-crypto/pnec-frontend-review/blob/feature/events-calendar/_includes/events-hub.html)

![Hosted OCS UI Builder with the Events JSON imported]({{ '/images/pnec-events/ocs-ui-builder.png' | relative_url }})

## Verification

The backend passed 202 pytest tests. Disposable MySQL 8.4.13 ran the migrations and CRUD workflow with legacy event and media fixtures. The Chromium integration verified creation, editing, cancellation after reload, deletion, category filtering, Spanish labels, and read-aloud dispatch with a synthetic voice. The mobile test covered keyboard selection, navigation, and layout. [Full homework report and OCS audit](https://github.com/samanviy17-crypto/pnec-backend-review/blob/feature/events-calendar/EVENTS-HOMEWORK.md)

![Mobile Events calendar]({{ '/images/pnec-events/mobile-calendar.png' | relative_url }})

![Synthetic event details showing the time, category, and location]({{ '/images/pnec-events/event-details.png' | relative_url }})

![Edited synthetic event still displays as cancelled after a browser reload]({{ '/images/pnec-events/crud-persistence.png' | relative_url }})

![Passing Events test output]({{ '/images/pnec-events/passing-tests.png' | relative_url }})
