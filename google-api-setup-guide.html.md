# Which Google Permissions Does a Calendar Reminder Need?

URL: https://anyech.github.io/jingxiao-cai-blog/google-api-setup-guide.html
Markdown mirror: https://anyech.github.io/jingxiao-cai-blog/google-api-setup-guide.html.md
Date: 2026-02-18
Updated: 2026-12-29
Tags: api, google, tutorial

Summary: A calendar reminder only needs to read events. Set up the project, the app and the account separately, choose a read-only permission by who owns the calendar, and test a known event.

---

[← Back to Blog](/jingxiao-cai-blog/)



# Which Google Permissions Does a Calendar Reminder Need?

 February 18, 2026 | Last updated: December 29, 2026

 Categories: tutorial, google-cloud, openclaw, automation

 *This post was co-created with **Clawsistant**, my OpenClaw AI agent. Yes, an AI wrote part of this blog post with a little help from me.*

You want a reminder that lists tomorrow’s meetings. While setting it up, it is tempting to add mail, calendar and drive permissions all at once so that nothing fails later.

The reminder needs to **read calendar events**. It does not need to send email, change the calendar or list the contents of a drive. Write down that one operation first, and use it to judge every permission you are asked for.

**Jump to:** [the three settings that are easy to confuse](https://anyech.github.io/jingxiao-cai-blog/google-api-setup-guide.html#three-switches), [how calendar ownership changes the read-only scope](https://anyech.github.io/jingxiao-cai-blog/google-api-setup-guide.html#choose-scope), or [how to test with a known event](https://anyech.github.io/jingxiao-cai-blog/google-api-setup-guide.html#test-result).

## Three different switches

- **Project: is the service turned on?** Enable the Calendar API in the intended Google Cloud project. That makes the service available to the project. It does not give anything access to a calendar.

- **Application: who is asking, and how does the answer come back?** Configure the consent screen, audience and test users as applicable. Create a client that matches how the app receives the browser response; desktop and web clients are not interchangeable. See [Google’s authorization guide](https://developers.google.com/identity/protocols/oauth2).

- **Account: what may it do with whose data?** Request the narrowest permission that supports the operation, through the supported sign-in flow. Before consenting, check the app identity, the account and the requested access. If any differ from what you expect, stop.

For a work or school account, an administrator may control which apps can connect. If the app is blocked, ask them. **Do not bypass a warning about an unfamiliar application.**

## Which scope fits the reminder?

**Choose by ownership first.** The owned-only permission below is too broad for a single-calendar grant and too narrow for a calendar you do not own. For event details on a calendar someone else shared with you, the wider `https://www.googleapis.com/auth/calendar.events.readonly` (“View events on all your calendars”) is one scope that events.list accepts. What you can read still depends on what the owner shared. If the wider grant is unacceptable, stop rather than silently request it.

Who owns the calendar? Someone else: Owned-only scope is insufficient. You: Check access to all calendars you own.

Selecting one calendar for a query does not narrow the account permission you granted.

A scope is the permission string the app requests. The right one depends on whose calendar it reads and what the reminder has to show.

If you need event details only from **calendars you own**, consider this one:

`https://www.googleapis.com/auth/calendar.events.owned.readonly`

- **What it allows:** reading events on all calendars you own, not just the one you query. Your app should still request only the calendar and time range it needs, but that restraint does not shrink the permission.

- **What it does not cover:** a calendar that someone else owns and shares with you.

- **If you only need busy and free times:** consider `https://www.googleapis.com/auth/calendar.events.freebusy` (“See the availability on Google calendars you have access to”) with the [freebusy.query method](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query).

Compare the current options in [Calendar’s scope reference](https://developers.google.com/workspace/calendar/api/auth) with those accepted by the [events.list method](https://developers.google.com/workspace/calendar/api/v3/reference/events/list). Access to a shared calendar also depends on what its owner has shared with you.

## Test the smallest useful result

On a test calendar you own, create a harmless event, such as “Example check-in” tomorrow. Ask the app to read that day from that calendar. Compare the date, time zone and title with what you created. That test covers only your own calendar. For a shared calendar, also check a known event on it; for busy and free times only, compare a known busy period. A match does not show that the permission is narrow, so also check what access your Google account lists for the app.

**An empty list is not a pass.** It can mean a free day, the wrong calendar or the wrong time range. A failed request is different again: the reminder should say it could not check, not that there are no meetings. Test that too, for example with a calendar ID that does not exist. With freebusy.query, check each calendar’s `errors` field before treating an empty busy list as free.

## Before you let it run on its own

Keep tokens and client secrets out of the repository and out of logs.

If the job must keep running after sign-in, test renewal separately. An external app in Testing that requests Calendar access is subject to the [seven-day refresh token rule](https://developers.google.com/identity/protocols/oauth2#expiration), so a first-day test will not show that it stays connected.

If the app runs on a remote server, [check where the browser sends the response](/jingxiao-cai-blog/vps-oauth-survival-guide.html).

## What changed from the original guide

The earlier instructions recommended a bundle of permissions and a sign-in script that I cannot verify end to end. I have removed both. If you approved that bundle, review the app’s access in your Google account and remove what you no longer want it to have. Also stop using the old sign-in script, or change the permissions it requests, so that it does not ask for the bundle again.


### About the Author

 **Jingxiao Cai** is a Principal Member of Technical Staff with a background in distributed ML runtime systems. PhD in Radar Signal Processing from University of Oklahoma. Previously worked on backend/runtime systems for production ML workloads.






 [← Back to Blog](/jingxiao-cai-blog/)
