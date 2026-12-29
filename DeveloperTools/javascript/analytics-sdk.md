---
description: >-
  Track page views and custom events in a JavaScript web game on VIVERSE with
  the VIVERSE Analytics SDK. Covers setup, events, viewing your data, errors, and
  privacy.
---

# Analytics SDK

***

The VIVERSE Analytics SDK records how players use your world: when they launch it, which areas they visit, and the actions you choose to track, such as finishing a level. You can see the results on the [Content Analytics](https://app.gitbook.com/s/4pMiThqqrBzfvP8uy5am/publishing-with-your-viverse-account#content-analytics) page in VIVERSE Studio.

{% hint style="info" %}
**The Analytics SDK is a pre-release**

This page covers version `0.1.0-rc9`. Method names and behavior can still change before the final release.
{% endhint %}

## Before you start

You need:

* A [VIVERSE App ID](https://app.gitbook.com/s/4pMiThqqrBzfvP8uy5am/how-to-publish#option-2-create-an-experience-create-an-app-id) for your world. You pass it to the SDK as `writeKey`.
* The [VIVERSE Analytics SDK package](https://github.com/VIVERSE-DOCS/viverse-docs/blob/main/samples/va-web-sdk-0.1.0-rc9.zip), `va-web-sdk-0.1.0-rc9.zip`.
* Access to your project's HTML page and static files.

You don't need VIVERSE login. The SDK counts anonymous visitors and doesn't use VIVERSE accounts.

## Set up the SDK

{% stepper %}
{% step %}
### Add the SDK file to your project

Copy `va.global.js` and `THIRD_PARTY_NOTICES.txt` from the package into your project, for example into a `vendor` folder next to `index.html`. The license notices must be published together with the SDK.
{% endstep %}

{% step %}
### Load the script

Add the script tag to your HTML page, before any code that uses it.

```html
<script
  src="./vendor/va.global.js"
  integrity="sha384-gYhpNv4uQO9Sp2mm5OeGHh50xU+QD+wsUUGmikQdb+1+SmadY3uLpSn7AKYXJWqx"
></script>
```

The `integrity` value lets the browser refuse the file if anyone has changed it. The value above works only for version `0.1.0-rc9`. For any other version, copy the value from the `va.global.js.sri` file in that version's package.
{% endstep %}

{% step %}
### Initialize the SDK

Call `create()` once, as soon as the page loads. Data collection starts immediately.

```javascript
const analytics = window.va;

analytics?.create({
  writeKey: 'YOUR_APP_ID',
  onError: (code, context) => {
    console.warn('[Analytics]', code, context);
  },
});
```

The `?.` keeps your game running if the script didn't load. Without it, a blocked script would cause an error in your own code.
{% endstep %}

{% step %}
### Track a page view and an event

```javascript
analytics?.page({ path: '/lobby' });
analytics?.track('level_complete', { level: '3' });
```
{% endstep %}
{% endstepper %}

## Events the SDK sends for you

The SDK sends these two events on its own, so don't track them yourself.

| Event | When it's sent | Properties |
| --- | --- | --- |
| `app_launch` | Each time `create()` succeeds, including after a page reload | None |
| `first_interaction` | The player's first click or touch after `create()`, once per page | `interaction_type`: `"click"` or `"touch"`<br>`time_to_first_interaction`: milliseconds since `create()` |

Keyboard and gamepad input don't trigger `first_interaction`. If players can start your game without clicking or tapping, track your own event for that moment, such as `game_start`.

## Track page views

Call `page()` when the player moves to a different area of your world, such as a lobby, level, or menu. You choose the path. The SDK doesn't detect these changes, because the browser's URL usually stays the same while someone plays.

```javascript
function onSceneOpened(sceneName) {
  analytics?.page({ path: '/' + sceneName });
}
```

Use short, consistent paths, such as `/lobby` or `/level/3`. The SDK removes any query string or `#fragment`.

## Track custom events

Call `track()` when something happens that you want to measure. Give the event a name and, if useful, properties that describe it.

```javascript
function onLevelComplete(level, seconds) {
  analytics?.track('level_complete', {
    level: String(level),
    duration: seconds < 60 ? 'under_1m' : 'over_1m',
  });
}
```

Property values must be strings, so convert numbers and booleans with `String()`.

These events are a good starting point for most games:

| Event | When to send it | Example properties |
| --- | --- | --- |
| `game_start` | The player starts playing | `{ mode: 'solo' }` |
| `level_start` | A level begins | `{ level: '3' }` |
| `level_complete` | The player finishes a level | `{ level: '3', duration: 'under_1m' }` |
| `level_fail` | The player loses or quits | `{ level: '3', reason: 'time_up' }` |
| `item_collected` | The player picks up a key item | `{ item: 'coin', level: '3' }` |

### Reserved names

Some names are reserved for the SDK's own fields:

* **Event names** can't start with `$`. The SDK doesn't send the event, and reports `reserved_event_name`.
* **Property names** can't start with `$`, or be `distinct_id`, `app_id`, or `token`. The SDK removes that property, sends the rest of the event, and reports `reserved_property`.

## See your data

Open [VIVERSE Studio](https://studio.viverse.com/), select **Content Analytics**, and choose your world and a date range. Here's where the data you send appears:

| What the SDK sends | Where to find it |
| --- | --- |
| Player sessions | **SDK-tracked sessions** and **Avg session length**, under **Engagement** |
| `first_interaction` | **Avg first interaction**, under **Engagement** |
| Returning visitors | **Next-day return rate** and the **Retention** table |
| Your `track()` events | **Custom events**. Select an event to see its property values. |

For a full tour of the page, see [Content Analytics](https://app.gitbook.com/s/4pMiThqqrBzfvP8uy5am/publishing-with-your-viverse-account#content-analytics) in the VIVERSE Studio guide.

## When players leave and return

You don't need to call anything when a player leaves, replays, or closes your game. The SDK keeps an anonymous visitor ID in the player's browser, so a returning player counts as the same visitor. A player who changes browser or device, or clears their browser data, counts as a new one.

## Handle errors

When it can report a problem, the SDK calls your `onError` function with one of these codes. If you don't provide one, it logs up to 10 warnings to the browser console.

| Code | What it means | How to fix it |
| --- | --- | --- |
| `not_initialized` | `page()` or `track()` was called before `create()`. The event is lost. | Call `create()` first. This always goes to the console, because `onError` isn't set yet. |
| `already_initialized` | `create()` was called more than once on the page. The extra call is ignored. | Call `create()` once per page load. |
| `reserved_event_name` | The event name starts with `$`. The event isn't sent. | Rename the event. `context` contains `event`. |
| `reserved_property` | A property name is reserved. The property is removed. | Rename the property. `context` contains `event` and `key`. |

## Test your integration

{% hint style="info" %}
There's no test mode. Events you send while testing, including from your own computer, are recorded under the App ID you use.
{% endhint %}

1. Open your world in a normal browser window with your ad blocker turned off.
2. Play through the moments you track.
3. Open the browser's developer tools and check the **Console** tab for `[Analytics]` warnings.
4. In [VIVERSE Studio](https://studio.viverse.com/), open **Content Analytics**, select your world, and check that your events are listed under **Custom events**.

Automated browsers, such as headless Chrome in a test suite, don't send events.

### Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| No events are sent | `page()` or `track()` ran before `create()` | Look for `not_initialized` in the console, and call `create()` first. |
| No events are sent, and there are no warnings | An ad blocker, or an automated browser | Turn off the ad blocker and use a normal browser. Players who use ad blockers may not be counted. |
| "Failed to find a valid digest in the 'integrity' attribute" | The `integrity` value and `va.global.js` don't match | Use the value from the `va.global.js.sri` file in the same package. |
| The script is blocked with a CORS error | `va.global.js` is on another domain that doesn't allow it | Serve the file from your own project. To use another domain, it must send CORS headers, and the script tag needs `crossorigin="anonymous"`. |

## Privacy

The VIVERSE privacy policy discloses this data collection, so your world doesn't need to ask players for consent to use this SDK.

### What the SDK collects

| Collected | Not collected |
| --- | --- |
| <ul><li>The events, properties, and paths you send</li><li>The page's URL</li><li>The URL and referrer the session started from</li><li>Browser, operating system, device type, language, timezone, and screen size</li><li>An anonymous visitor ID</li></ul> | <ul><li>VIVERSE account IDs</li><li>URL query strings and fragments</li><li>Marketing parameters (<code>utm_*</code>) and ad click IDs</li><li>Session recordings</li></ul> |

As with any web request, the analytics service also receives the player's IP address. The SDK sets no cookies. It stores its data, including the visitor ID, in the browser's `localStorage` and `sessionStorage`.

### Your responsibilities

{% hint style="danger" %}
**Never send personal data**

Don't put names, email addresses, phone numbers, account IDs, tokens, or text typed by players in event names, properties, or paths. Send general values instead, such as `level: '3'` or `result: 'win'`.
{% endhint %}

Don't put personal data in your page's URL path either, because the SDK sends it with every event.

## Update to a new version

Replace `va.global.js` and the `integrity` value together. The browser blocks the new file if you keep the old value. Always use a fixed version of the file, never a "latest" link whose contents change.

<details>

<summary>Updating from an earlier pre-release</summary>

Version numbers restarted at `0.1.0`, so `0.1.0-rc9` is newer than `v0.3.0-rc11`. Remove these calls before you update, because calling them now throws a `TypeError`:

* `va.grantConsent()` and `va.revokeConsent()`. Collection starts when you call `create()`.
* `va.reset()` and `va.destroy()`. They made returning players count as new visitors.

Also rename any events or properties that use [reserved names](analytics-sdk.md#reserved-names).

</details>

## API reference

Call every method on `window.va`. None of them return a value.

| Method | Parameters | What it does |
| --- | --- | --- |
| `create({ writeKey, onError })` | `writeKey` (string, required): your VIVERSE App ID<br>`onError` (function, optional): called with `code` and, for some errors, `context` | Starts the SDK and data collection. Call it once, before the other methods. |
| `page({ path })` | `path` (string, required): the area of your world | Records a page view. |
| `track(name, properties)` | `name` (string, required): the event name<br>`properties` (object, optional): names and string values | Records a custom event. A value that is an `http(s)://` URL is sent without its query string and fragment. |
| `flush()` | None | Does nothing. Events are sent automatically. |

## Use an AI coding agent

The SDK package includes an integration guide for AI coding agents, such as Claude Code and Cursor. Give your agent the `skills/viverse-analytics` folder, then ask it to add VIVERSE Analytics to your project.
