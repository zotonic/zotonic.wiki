## Current situation

Currently we use the local server time, as provided by the erlang vm.
All dates in the database are stored as UTC and converted to this local time.

## Proposal

Show all dates on the web pages in the local time zone of the user.
This encompasses:

 * Use UTC in all parts of Zotonic
 * Map from the local time of the user to UTC on submit of dates in forms
 * Display local time on all pages

## Problem

The User-Agent does not add a Date header to the request. Because of this we don't know the local time of the user unless we have a postback with the timezone offset.

## Solution

 * If timezone offset is unknown, then show all dates as UTC
 * Use Javascript to convert these to local time
 * The user-agent probe also posts the timezone offset, this is stored in the session for subsequent requests

