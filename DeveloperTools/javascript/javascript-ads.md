---
description: >-
  Add banner, mid-roll, and rewarded ads to a JavaScript web game on VIVERSE
  with the VIVERSE Ad SDK. Covers setup, pausing, ad-free players, and rewards.
hidden: true
---

# Javascript ADS

***

{% hint style="info" %}
For a Unity game, use the [Unity ads quickstart](../unity/unity-ads.md) instead. The Unity package loads this SDK for you.
{% endhint %}

{% hint style="warning" %}
**The Ad SDK is in invite-only beta**

Submit your game for [review](https://app.gitbook.com/s/4pMiThqqrBzfvP8uy5am/content-review) before you make it public with ads. VIVERSE must approve every game that uses the Ad SDK before its ads go live.
{% endhint %}

## Before you start

The VIVERSE Ad SDK runs only on the VIVERSE platform. If you open your game directly on your own computer, `init()` fails and no ads appear, so build your game to keep working when the SDK fails to initialize. To test ads, upload your game to VIVERSE and open it with the preview in VIVERSE Studio.

You need:

* A [VIVERSE App ID](https://app.gitbook.com/s/4pMiThqqrBzfvP8uy5am/how-to-publish#option-2-create-an-experience-create-an-app-id) for your game.
* A game you can publish to VIVERSE for testing.

## Ad formats on this page

The SDK supports five ad formats. Banner ads stay on screen while the game runs. Mid-roll ads are the Overlay and Video formats, and rewarded ads are the Reward Overlay and Reward Video formats.

| Format         | Type                                               | Who starts it             | Method                |
| -------------- | -------------------------------------------------- | ------------------------- | --------------------- |
| Banner         | Display ad in a fixed spot; doesn't pause the game | Your game                 | `showBanner()`        |
| Overlay        | Mid-roll, full-screen interstitial                 | Your game, between levels | `showOverlay()`       |
| Video          | Mid-roll, video interstitial                       | Your game, between levels | `showVideo()`         |
| Reward Overlay | Rewarded, full-screen video, image, or text | The player, from a button | `showRewardOverlay()` |
| Reward Video   | Rewarded, full-screen video, up to 30s | The player, from a button | `showRewardVideo()`   |

## Set up the SDK

Load the SDK script, then initialize it once before you call any `show` method.

{% stepper %}
{% step %}
### Add the SDK script

Add the versioned SDK script to your HTML page. Use a versioned URL in production so an SDK update can't change your game's behavior without warning.

```html
<script src="https://www.viverse.com/static-assets/viverse-ad-sdk/0.0.9/viverse-ad-sdk.umd.js"></script>
```

In the PlayCanvas Editor, open your project **Settings**, find **External Scripts**, and add the same URL.

<details>

<summary>Load the script at runtime instead</summary>

If you load the SDK conditionally, wait for the script's `onload` event before you use it. Until then, `window.ViverseAdSDK` is undefined.

```javascript
function loadViverseAdSDK() {
  return new Promise((resolve, reject) => {
    const script = document.createElement('script');
    script.src = 'https://www.viverse.com/static-assets/viverse-ad-sdk/0.0.9/viverse-ad-sdk.umd.js';
    script.onload = resolve;
    script.onerror = reject;
    document.head.appendChild(script);
  });
}

try {
  await loadViverseAdSDK();
} catch (error) {
  // The script was blocked or didn't load. Keep the game playable without ads.
  console.error('VIVERSE Ad SDK failed to load:', error);
}
```

</details>
{% endstep %}

{% step %}
### Initialize the SDK

The SDK is a global singleton at `window.ViverseAdSDK`. Call `init()` once and wait for it to finish before you show any ad.

```javascript
const viverseAds = window.ViverseAdSDK;
let adsReady = false;

try {
  await viverseAds.init({ appId: 'YOUR_APP_ID' });
  adsReady = true;
} catch (error) {
  // Ads are unavailable. Keep the game playable without them.
  console.error('VIVERSE Ad SDK initialization failed:', error);
}
```
{% endstep %}
{% endstepper %}

## Pause and resume your game during an ad

Overlay, Video, and both rewarded formats cover the screen, so your game must stop while the ad plays. Banner ads don't need this. The SDK tells you when to pause and when to resume through callbacks.

| Callback       | What your game does                                                     |
| -------------- | ----------------------------------------------------------------------- |
| `onBreakStart` | Pause gameplay, animations, input, background music, and sound effects. |
| `onBreakEnd`   | Resume everything you paused.                                           |
| `onAdError`    | Resume everything you paused, and let the game continue.                |

Pause in `onBreakStart`, not when you call a `show` method. Some players never see an ad, and for them `onBreakStart` doesn't fire, so a game that pauses early stays paused. See [Players who don't see ads](javascript-ads.md#players-who-dont-see-ads).

Resume in both `onBreakEnd` and `onAdError`. `onAdError` fires instead of an ad when no ad is available, during the mid-roll cooldown, or while another ad is still running, and it can fire before `onBreakStart`. Make your pause and resume functions safe to call more than once.

```javascript
let paused = false;

function pauseForAd() {
  if (paused) return;
  paused = true;
  pauseGame();   // your game: stop the loop, input, and audio
}

function resumeAfterAd() {
  if (!paused) return;
  paused = false;
  resumeGame();  // your game: restart the loop, input, and audio
}
```

{% hint style="warning" %}
Never block gameplay because an ad failed. Ad blockers, network errors, and empty ad inventory usually arrive as `onAdError`. Sometimes nothing fires at all, for example when an ad blocker stops only some of the ad scripts. Your game must continue normally in every case.
{% endhint %}

## Players who don't see ads

Depending on the player's account and the world's settings, such as VIVERSE Plus membership or Kids Mode, VIVERSE may skip some or all ads. When it skips an ad, the callbacks work differently.

| Format                          | What happens when VIVERSE skips the ad                                                                                               |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Banner | Nothing is shown, no callbacks fire, and the SDK hides the banner's container with `display: none`. |
| Overlay and Video | Nothing is shown, and no callbacks fire. |
| Reward Overlay and Reward Video | The ad may play as usual, or be skipped. When it's skipped, only `onRewardGranted` fires, and the player gets the reward right away. |

Your game must never wait for a callback before it continues. Pause only in `onBreakStart`, and make sure the game returns to normal after `onRewardGranted` even when `onBreakStart` and `onBreakEnd` never fire.

## When no ad is available

Not every request returns an ad. When none is available, the SDK calls `onAdError` and your game carries on.

* **Video fills less often.** Video and Reward Video ads come from a different ad pipeline than Overlay and Reward Overlay ads, and fill less often. It's normal for a Reward Overlay to fill while a Reward Video doesn't.
* **Privacy settings lower fill rates.** If a player hasn't accepted advertising cookies, has Global Privacy Control turned on, or is playing in an in-app browser such as a social app's, VIVERSE serves limited ads. Limited ads fill less often, especially for video.
* **Error codes.** Errors passed on from Google Ad Manager, such as error `303`, mean no ad source returned an ad. They don't indicate a problem with your integration. The SDK doesn't yet report error types such as "no fill", so treat any `onAdError` as "no ad this time". A future SDK release will add specific error types.

## Show banner ads

A banner ad sits in a fixed spot on the screen, such as the top, bottom, or side, while the game keeps running. It doesn't pause the game, and it can show at the same time as a mid-roll or rewarded ad.

Banners come in these sizes only:

| Size      | Typical use                     |
| --------- | ------------------------------- |
| `728x90`  | Top or bottom of a desktop page |
| `300x50`  | Top or bottom of a phone screen |
| `300x250` | Side panel or menu screen       |
| `336x280` | Side panel or menu screen       |
| `160x600` | Tall side column on desktop     |

{% stepper %}
{% step %}
### Add a container element

Add an empty element for the banner to your page, and position it where it won't cover your game's controls.

```html
<div id="banner-ad-container"></div>
```

```css
#banner-ad-container {
  position: fixed;
  bottom: 8px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;
}
```

Leave the container's width and height unset, and pass a size to `showBanner()`. If you don't pass a size, the SDK uses the container's current size, which must match a supported size exactly, or `showBanner()` throws an error.
{% endstep %}

{% step %}
### Show the banner

Call `showBanner()` with the container's ID after `init()` resolves. Use `sizeMapping` to pick a size that fits the player's screen. Each entry applies when the browser window is at least `viewport` pixels wide and tall.

```javascript
let bannerAd = null;

function showBannerAd() {
  if (!adsReady || bannerAd) return;

  try {
    bannerAd = viverseAds.showBanner('banner-ad-container', {
      sizeMapping: [
        { viewport: [768, 0], size: [728, 90] }, // desktop and tablet
        { viewport: [0, 0], size: [300, 50] },   // phones
      ],
      onAdError: (error) => {
        console.warn('Banner ad not shown:', error);
      },
    });
  } catch (error) {
    console.warn('Banner ad not shown:', error);
  }
}
```

To always use one size, pass `size: [728, 90]` instead of `sizeMapping`.
{% endstep %}

{% step %}
### Remove the banner when you're done

Call `destroy()` when you no longer want the banner, for example when the player leaves the main menu.

```javascript
function hideBannerAd() {
  bannerAd?.destroy();
  bannerAd = null;
}
```
{% endstep %}
{% endstepper %}

For players who don't see ads, the SDK hides the container by setting it to `display: none`, and no callbacks fire. The container takes up no space and doesn't block clicks. If you reuse the same element for something else, set its `display` value yourself.

## Show mid-roll ads between levels

Show Overlay or Video ads at natural breaks, such as after a level ends and before the next one loads. Don't show one when the game first starts, before the player has played anything.

Overlay and Video share a 30-second cooldown, and the SDK enforces it for you. If you call either one during the cooldown, or while another ad is running, the SDK calls `onAdError` and your game carries on. You don't need your own cooldown timer.

The cooldown starts when VIVERSE accepts a request, even if no ad is returned. For example, if a Video request finds no ad, an Overlay requested right after it is rejected too. Rewarded ads don't use this cooldown.

```javascript
function showMidrollAd({ video = false } = {}) {
  if (!adsReady) return;

  const callbacks = {
    onBreakStart: () => pauseForAd(),
    onBreakEnd: () => resumeAfterAd(),
    onAdError: (error) => {
      // No ad, still in the cooldown, or another ad is running. Carry on.
      resumeAfterAd();
      console.warn('Mid-roll ad not shown:', error);
    },
  };

  try {
    if (video) {
      viverseAds.showVideo(callbacks);
    } else {
      viverseAds.showOverlay(callbacks);
    }
  } catch (error) {
    resumeAfterAd();
    console.warn('Mid-roll ad not shown:', error);
  }
}

// Example: show a mid-roll ad between levels
function onLevelComplete() {
  showMidrollAd();
  loadNextLevel();
}
```

`showVideo()` passes a `skipped` boolean to `onBreakEnd` if you want to log whether the player skipped the video.

## Show rewarded ads

A rewarded ad gives the player something in exchange for watching, such as an extra life. The player must start it. Show it only from a button or similar control the player chooses, such as **Watch an ad to continue**, and never autoplay it.

Grant the reward only inside `onRewardGranted`. Don't grant it in `onBreakEnd`, which doesn't fire when VIVERSE skips the ad.

Reward Video generally pays more than Reward Overlay, but fills less often. To get the most from each request, ask for a Reward Video first, and fall back to a Reward Overlay when the video request fails. The example below does this. Because the SDK doesn't yet report why a request failed, it falls back on any error.

The example also reports when the request is finished, so you can disable the button while a request is in progress. Some ad blockers stop every callback, so it stops waiting after 10 seconds if no ad has started.

```javascript
const AD_WAIT_MS = 10000;

function showRewardedAd(grantReward, onFinished = () => {}) {
  if (!adsReady) {
    onFinished();
    return;
  }

  let rewarded = false;
  let finished = false;
  let waitTimer;

  function finish() {
    clearTimeout(waitTimer);
    if (finished) return;
    finished = true;
    onFinished();
  }

  function callbacks(onNoAd) {
    return {
      onBreakStart: () => {
        clearTimeout(waitTimer);
        pauseForAd();
      },
      onRewardGranted: () => {
        if (rewarded) return; // grant once
        rewarded = true;
        grantReward();
        if (!paused) finish(); // skipped ads have no onBreakEnd
      },
      onBreakEnd: () => {
        resumeAfterAd();
        finish();
      },
      onAdError: (error) => {
        resumeAfterAd();
        console.warn('Rewarded ad not shown:', error);
        if (rewarded || finished) finish(); // don't start another ad after giving up
        else onNoAd();
      },
    };
  }

  function request(method, options) {
    clearTimeout(waitTimer);
    waitTimer = setTimeout(finish, AD_WAIT_MS);
    try {
      viverseAds[method](options);
    } catch (error) {
      options.onAdError(error);
    }
  }

  // Try Reward Video first, then Reward Overlay.
  request('showRewardVideo', callbacks(() =>
    request('showRewardOverlay', callbacks(() => {
      showMessage('No ad is available right now. Try again later.');
      finish();
    }))));
}

// Example: wire the reward to a Game Over button
const reviveButton = document.getElementById('watch-ad-to-revive');

reviveButton.addEventListener('click', () => {
  reviveButton.disabled = true;
  showRewardedAd(
    () => revivePlayer(),
    () => { reviveButton.disabled = false; },
  );
});
```

{% hint style="info" %}
**When `onRewardGranted` fires**

For Reward Video, `onRewardGranted` fires when the ad starts playing, not when the video finishes. Players get the reward even if they skip the video.
{% endhint %}

{% hint style="danger" %}
**Don't use rewarded ads for valuable rewards**

`onRewardGranted` runs in your game's page, so a player can trigger it without watching an ad, for example from the browser's developer tools. Don't tie high-value or tradable rewards to it. If your game has its own server, validate rewards there.
{% endhint %}

## Ad policies

Games that break these rules won't be approved for ads:

* Keep banners in a fixed spot, such as the top, bottom, or side of the screen.
* Don't hide a banner so players never see it, for example with `display: none`, zero opacity, or by moving it off screen. A banner doesn't have to stay in view at all times.
* Don't enlarge a banner to cover the whole page.
* Don't encourage players to click ads. For example, don't offer rewards for clicking an ad, or place buttons where players might click an ad by mistake.
* Don't require players to turn off their ad blocker to play.
* Don't set or change ad targeting values. Changing them violates the VIVERSE Ads Terms of Use. See [Ad targeting and privacy](javascript-ads.md#ad-targeting-and-privacy).

### Ad targeting and privacy

The SDK sets every ad request's targeting values for you, so you don't pass them in your code. The only one you control is whether your world is tagged Kids Friendly.

| Value                                                         | How VIVERSE sets it                                                                                                                                                                                                                      |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `is_kids_friendly`                                            | From the Kids Friendly tag in your world's settings in VIVERSE Studio, which the SDK reads when it requests an ad. Worlds without the tag are `false`. Tag your world accurately.                                                        |
| `non_personalized`, `restrict_data_processing`, `limited_ads` | For each player, from their consent and privacy settings. All three are `true` when the player has rejected advertising cookies, when their consent isn't available, such as in an in-app browser, or when Global Privacy Control is on, even if they accepted cookies. When a US player has opted out of the sale or sharing of their data, `non_personalized` and `restrict_data_processing` are `true`. Otherwise, all three are `false` for players who accepted advertising cookies. |

## Test your integration

{% hint style="danger" %}
Ads shown during preview and testing are live ads, but will not count toward your earnings. Please refrain from repeated clicks when testing as this may be flagged as invalid traffic.
{% endhint %}

Ads appear only when your game runs on VIVERSE. Upload a build to VIVERSE, open it with the preview in VIVERSE Studio, then check each item below.

* Banner ads appear in their fixed spot, at a size that fits the screen, and don't cover game controls.
* Mid-roll ads appear between levels and never at game start.
* A mid-roll ad requested within 30 seconds of the last one triggers `onAdError`, and the game carries on.
* Gameplay, input, music, and sound effects stop during every ad and resume afterward.
* The game keeps running when an ad fails. To test this, turn on an ad blocker.
* Rewarded ads start only from a player action, and each ad grants its reward once.
* When a Reward Video request fails, a Reward Overlay is requested instead.
* The rewarded ad button is disabled while a request is in progress, and works again afterward.
* The game never gets stuck waiting for a callback, including when an ad is skipped.

When everything works, submit your game for review before you make it public.

## API reference

These are the methods and callbacks this page uses. Call every method on `window.ViverseAdSDK` after `init()` resolves. Only one ad can show at a time, apart from banner ads.

| Method                           | Callbacks                                                                        | Returns           |
| -------------------------------- | -------------------------------------------------------------------------------- | ----------------- |
| `init({ appId })`                | None. Returns a promise.                                                         | `Promise`         |
| `showBanner(elementId, options)` | `onAdReady`, `onAdError(error)`. Also takes `size` or `sizeMapping`.             | `BannerAd`        |
| `showOverlay(options)`           | `onAdReady`, `onBreakStart`, `onBreakEnd`, `onAdError(error)`                    | `OverlayAd`       |
| `showVideo(options)`             | `onBreakStart`, `onBreakEnd(skipped)`, `onAdError(error)`                        | `VideoAd`         |
| `showRewardOverlay(options)`     | `onAdReady`, `onBreakStart`, `onRewardGranted`, `onBreakEnd`, `onAdError(error)` | `RewardOverlayAd` |
| `showRewardVideo(options)`       | `onBreakStart`, `onRewardGranted`, `onBreakEnd(skipped)`, `onAdError(error)`     | `RewardVideoAd`   |

All callbacks are optional, and when VIVERSE skips an ad, some or all of them don't fire. `onAdReady` fires when the ad has loaded, just before it displays. Call `destroy()` on a `BannerAd` to remove the banner.
