---
description: >-
  Add banner, mid-roll, and rewarded ads to a Unity WebGL game on VIVERSE with
  the VIVERSE Ad SDK. Covers setup, pausing, ad-free players, and rewards.
hidden: true
---

# C# ADS

***

{% hint style="info" %}
**The Ad SDK is a separate package**

Ads are not part of the [VIVERSE Unity SDK](viverse-unity-sdk.md). Import the VIVERSE Ad SDK Unity package alongside it. The package includes its own WebGL bridge, so you don't add a script tag to your WebGL template.
{% endhint %}

{% hint style="warning" %}
**The Ad SDK is in invite-only beta**

Submit your game for [review](https://app.gitbook.com/s/4pMiThqqrBzfvP8uy5am/content-review) before you make it public with ads. VIVERSE must approve every game that uses the Ad SDK before its ads go live.
{% endhint %}

## Before you start

The VIVERSE Ad SDK runs only on the VIVERSE platform. In the Unity Editor, the package simulates every ad so you can test your game logic, but real ads appear only in a WebGL build uploaded to VIVERSE and opened with the preview in VIVERSE Studio.

You need:

* A Unity project with the **WebGL** build target.
* A [VIVERSE App ID ](https://app.gitbook.com/s/4pMiThqqrBzfvP8uy5am/how-to-publish#option-2-create-an-experience-create-an-app-id)for your game.
* The [VIVERSE Ad SDK Unity package](https://github.com/VIVERSE-DOCS/viverse-docs/raw/main/samples/VADK_v0.0.9_prod.unitypackage), `VADK_v0.0.9_prod.unitypackage`.

## Ad formats on this page

The SDK supports five ad formats. Banner ads stay on screen while the game runs. Mid-roll ads are the Overlay and Video formats, and rewarded ads are the Reward Overlay and Reward Video formats.

| Format         | Type                                               | Who starts it             | Method                     |
| -------------- | -------------------------------------------------- | ------------------------- | -------------------------- |
| Banner         | Display ad in a fixed spot; doesn't pause the game | Your game                 | `ShowBannerAsync()`        |
| Overlay        | Mid-roll, full-screen interstitial                 | Your game, between levels | `ShowOverlayAsync()`       |
| Video          | Mid-roll, video interstitial                       | Your game, between levels | `ShowVideoAsync()`         |
| Reward Overlay | Rewarded, full-screen video, image, or text | The player, from a button | `ShowRewardOverlayAsync()` |
| Reward Video   | Rewarded, full-screen video, up to 30s | The player, from a button | `ShowRewardVideoAsync()`   |

## Set up the package

Import the package, add the client components to your first scene, and initialize the SDK once at startup.

{% stepper %}
{% step %}
### Import the package

In Unity, open **Assets > Import Package > Custom Package** and select `VADK_v0.0.9_prod.unitypackage`. The scripts use the `ViverseAdSDK` namespace.

The package includes a sample scene, `ViverseAdFullscreenButtonTestScene`, with a button for each ad format. Its test UI uses the Input System package. If your project doesn't use the Input System, clear the `Assets/Scenes` folder and `ViverseAdFullscreenTestUIBuilder.cs` in the import dialog.
{% endstep %}

{% step %}
### Add the client components

In your first scene, create an empty GameObject named `ViverseAdsClient` and add the component with the same name. Then add a GameObject for each kind of ad you use, in the same way:

* `ViverseAdsFullscreenClient` for mid-roll and rewarded ads.
* `ViverseAdsBannerClient` for banner ads.

All three components persist across scene loads. Give each GameObject a name that is unique in your scenes, because the WebGL bridge sends callbacks to it by name.
{% endstep %}

{% step %}
### Initialize the SDK

Call `InitAsync` once at startup, before you show any ad. It returns `true` when the SDK is ready.

```csharp
// VIVERSE Ad SDK 0.0.9 — Unity C#
using UnityEngine;
using ViverseAdSDK;

public class AdsBootstrap : MonoBehaviour
{
    [SerializeField] private string appId = "YOUR_APP_ID";

    private async void Start()
    {
        bool ready = await ViverseAdsClient.Instance.InitAsync(appId);
        if (!ready)
        {
            // Ads are unavailable. Keep the game playable without them.
            Debug.LogWarning("VIVERSE Ad SDK initialization failed.");
        }
    }
}
```

Check `ViverseAdsClient.Instance.IsInitialized` before each ad request, or subscribe to the `OnInitialized` and `OnInitializeFailed` events.
{% endstep %}
{% endstepper %}

## Pause and resume your game during an ad

Overlay, Video, and both rewarded formats cover the screen, so your game must stop while the ad plays. Banner ads don't need this. `ViverseAdsFullscreenClient` raises events that tell you when to pause and when to resume.

| Event          | What your game does                                                     |
| -------------- | ----------------------------------------------------------------------- |
| `OnBreakStart` | Pause gameplay, animations, input, background music, and sound effects. |
| `OnBreakEnd`   | Resume everything you paused.                                           |
| `OnError`      | Resume everything you paused, and let the game continue.                |

Pause in `OnBreakStart`, not when you call a `Show...Async` method. Some players never see an ad, and for them `OnBreakStart` doesn't fire, so a game that pauses early stays paused. See [Players who don't see ads](unity-ads.md#players-who-dont-see-ads).

Resume in both `OnBreakEnd` and `OnError`. `OnError` fires instead of an ad when no ad is available, during the mid-roll cooldown, or while another ad is still running.

{% hint style="warning" %}
**Don't wait for a `Show...Async` task**

A completed task doesn't mean the player saw an ad, and some tasks never complete:

* **Overlay and Reward Overlay:** the task completes when the ad is ready. When VIVERSE skips the ad, the task never completes, so code that awaits it gets stuck.
* **Video and Reward Video:** `OnReady` fires and the task completes as soon as the request is accepted, before an ad has loaded, and even when VIVERSE skips the ad. Later failures arrive only through `OnError`, not the task.

Drive your game from the events, and treat the task only as a way to catch early request failures.
{% endhint %}

The `AdBreakManager` component below handles pausing and rewards for the rest of this page. It pauses with `Time.timeScale` and `AudioListener.pause`; replace those with your game's own pause logic if you have it.

The component stays loaded when the scene changes. If it were destroyed with its scene while an ad was playing, it would never receive `OnBreakEnd`, so `Time.timeScale` would stay at `0` and your audio would stay paused. Add it to one root GameObject in your first scene, and call it from any scene through `AdBreakManager.Instance`.

```csharp
// VIVERSE Ad SDK 0.0.9 — Unity C#
using System;
using System.Collections;
using System.Threading.Tasks;
using UnityEngine;
using ViverseAdSDK;

public class AdBreakManager : MonoBehaviour
{
    public static AdBreakManager Instance { get; private set; }

    private const float AdWaitSeconds = 10f;

    private bool _paused;
    private float _timeScaleBeforeAd = 1f;
    private Action _pendingReward;
    private Action _onRewardFinished;
    private Coroutine _rewardWait;

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject); // keep the first one
            return;
        }
        Instance = this;
        DontDestroyOnLoad(gameObject); // keep running when the scene changes
    }

    private void Start()
    {
        if (Instance != this) return;
        var ads = ViverseAdsFullscreenClient.Instance;
        ads.OnBreakStart    += HandleBreakStart;
        ads.OnBreakEnd      += HandleBreakEnd;
        ads.OnError         += HandleError;
        ads.OnRewardGranted += HandleRewardGranted;
    }

    private void OnDestroy()
    {
        if (Instance != this) return;
        Instance = null;
        var ads = ViverseAdsFullscreenClient.Instance;
        if (ads == null) return;
        ads.OnBreakStart    -= HandleBreakStart;
        ads.OnBreakEnd      -= HandleBreakEnd;
        ads.OnError         -= HandleError;
        ads.OnRewardGranted -= HandleRewardGranted;
    }

    private bool AdsReady =>
        ViverseAdsClient.Instance != null && ViverseAdsClient.Instance.IsInitialized;

    private static bool IsRewarded(FullscreenAdHandle handle) =>
        handle.Format == FullscreenAdFormat.RewardOverlay ||
        handle.Format == FullscreenAdFormat.RewardVideo;

    private void HandleBreakStart(FullscreenAdHandle handle)
    {
        StopRewardWait();
        PauseForAd();
    }

    private void HandleBreakEnd(FullscreenAdHandle handle, bool skipped)
    {
        ResumeAfterAd();
        if (IsRewarded(handle)) FinishRewardedAd();
    }

    private void HandleError(FullscreenAdHandle handle, string message)
    {
        ResumeAfterAd();
        Debug.LogWarning($"Ad not shown ({handle.Format}): {message}");
        if (!IsRewarded(handle)) return;

        // No Reward Video, and the player is still waiting: try a Reward Overlay instead.
        if (handle.Format == FullscreenAdFormat.RewardVideo && _pendingReward != null && _rewardWait != null)
        {
            StartRewardWait();
            ObserveRequest(ViverseAdsFullscreenClient.Instance.ShowRewardOverlayAsync());
            return;
        }

        _pendingReward = null;
        FinishRewardedAd();
    }

    // Observes a request without waiting on it, so nothing here blocks the game
    // if the task never completes.
    private static async void ObserveRequest(Task<FullscreenAdHandle> request)
    {
        try { await request; }
        catch (Exception) { /* OnError has already resumed the game. */ }
    }

    // Safe to call more than once.
    private void PauseForAd()
    {
        if (_paused) return;
        _paused = true;
        _timeScaleBeforeAd = Time.timeScale;
        Time.timeScale = 0f;
        AudioListener.pause = true;
    }

    private void ResumeAfterAd()
    {
        if (!_paused) return;
        _paused = false;
        Time.timeScale = _timeScaleBeforeAd;
        AudioListener.pause = false;
    }

    // Mid-roll and rewarded methods follow in the next sections.
}
```

{% hint style="warning" %}
Never block gameplay because an ad failed. Ad blockers, network errors, and empty ad inventory usually arrive as `OnError`. Sometimes nothing fires at all, for example when an ad blocker stops only some of the ad scripts. Your game must continue normally in every case.
{% endhint %}

## Players who don't see ads

Depending on the player's account and the world's settings, such as VIVERSE Plus membership or Kids Mode, VIVERSE may skip some or all ads. When it skips an ad, the events work differently.

| Format                          | What happens when VIVERSE skips the ad                                                                                                 |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Banner | Nothing is shown, no events fire, and the `ShowBannerAsync` task never completes. The SDK hides the banner's container, so it doesn't block clicks. See [Show banner ads](unity-ads.md#show-banner-ads). |
| Overlay | Nothing is shown, no events fire, and the task never completes. |
| Video | Nothing is shown. `OnReady` fires and the task completes, but no other events follow. |
| Reward Overlay | The ad may play as usual, or be skipped. When it's skipped, only `OnRewardGranted` fires, the player gets the reward right away, and the task never completes. |
| Reward Video | The ad may play as usual, or be skipped. When it's skipped, only `OnReady` and `OnRewardGranted` fire, the player gets the reward right away, and the task completes. |

Your game must never wait for an event or a task before it continues. Pause only in `OnBreakStart`, and make sure the game returns to normal after `OnRewardGranted` even when `OnBreakStart` and `OnBreakEnd` never fire.

## When no ad is available

Not every request returns an ad. When none is available, `OnError` fires and your game carries on.

* **Video fills less often.** Video and Reward Video ads come from a different ad pipeline than Overlay and Reward Overlay ads, and fill less often. It's normal for a Reward Overlay to fill while a Reward Video doesn't.
* **Privacy settings lower fill rates.** If a player hasn't accepted advertising cookies, has Global Privacy Control turned on, or is playing in an in-app browser such as a social app's, VIVERSE serves limited ads. Limited ads fill less often, especially for video.
* **Error codes.** Errors passed on from Google Ad Manager, such as error `303`, mean no ad source returned an ad. They don't indicate a problem with your integration. The SDK doesn't yet report error types such as "no fill", so treat any `OnError` as "no ad this time". A future SDK release will add specific error types.

## Show banner ads

A banner ad sits in a fixed spot on the screen, such as the top, bottom, or side, while the game keeps running. It doesn't pause the game, and it can show at the same time as a mid-roll or rewarded ad. The package places the banner over your game's canvas, at the anchor and size you choose.

| `BannerSize`              | Pixels    | Typical use                 |
| ------------------------- | --------- | --------------------------- |
| `Leaderboard_728x90`      | 728 × 90  | Top or bottom on desktop    |
| `MobileBanner_300x50`     | 300 × 50  | Top or bottom on phones     |
| `MediumRectangle_300x250` | 300 × 250 | Side panel or menu screen   |
| `LargeRectangle_336x280`  | 336 × 280 | Side panel or menu screen   |
| `WideSkyscraper_160x600`  | 160 × 600 | Tall side column on desktop |

`BannerAnchor` sets the position: `TopLeft`, `Top`, `TopRight`, `MiddleLeft`, `Middle`, `MiddleRight`, `BottomLeft`, `Bottom`, or `BottomRight`.

The `BannerManager` component below shows one banner and removes it when you're done. The `ShowBannerAsync` task never completes when VIVERSE skips the ad, so the component gets the banner's ID from the `OnBannerReady` event instead of awaiting the task.

Like `AdBreakManager`, this component stays loaded when the scene changes. The banner itself stays on screen until you remove it, and removing it needs the ID that this component stores. If the component were destroyed with its scene, you couldn't remove the banner. Add it to its own root GameObject in your first scene.

```csharp
// VIVERSE Ad SDK 0.0.9 — Unity C#
using System;
using System.Threading.Tasks;
using UnityEngine;
using ViverseAdSDK;

public class BannerManager : MonoBehaviour
{
    public static BannerManager Instance { get; private set; }

    private bool _requested;
    private bool _hideWhenReady;
    private string _bannerId;

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject); // keep the first one
            return;
        }
        Instance = this;
        DontDestroyOnLoad(gameObject); // keep running when the scene changes
    }

    private void Start()
    {
        if (Instance != this) return;
        var banners = ViverseAdsBannerClient.Instance;
        banners.OnBannerReady += HandleBannerReady;
        banners.OnBannerError += HandleBannerError;
    }

    private void OnDestroy()
    {
        if (Instance != this) return;
        Instance = null;
        var banners = ViverseAdsBannerClient.Instance;
        if (banners == null) return;
        banners.OnBannerReady -= HandleBannerReady;
        banners.OnBannerError -= HandleBannerError;
    }

    public void ShowBanner()
    {
        _hideWhenReady = false; // cancel any earlier hide request
        if (_requested) return; // one banner at a time
        if (ViverseAdsClient.Instance == null || !ViverseAdsClient.Instance.IsInitialized) return;
        _requested = true;

        var options = new BannerOptions
        {
            Size = Application.isMobilePlatform
                ? BannerSize.MobileBanner_300x50
                : BannerSize.Leaderboard_728x90,
            Anchor = BannerAnchor.Bottom,
            MarginPx = 8,
        };
        ObserveRequest(ViverseAdsBannerClient.Instance.ShowBannerAsync(options));
    }

    public void HideBanner()
    {
        if (!_requested) return;
        if (_bannerId == null)
        {
            _hideWhenReady = true; // still loading: remove it in HandleBannerReady
            return;
        }

        string bannerId = _bannerId;
        _bannerId = null;
        _requested = false;
        ViverseAdsBannerClient.Instance.HideBanner(bannerId);
    }

    private void HandleBannerReady(string bannerId)
    {
        _bannerId = bannerId;
        if (!_hideWhenReady) return;
        _hideWhenReady = false;
        HideBanner();
    }

    private void HandleBannerError(string bannerId, string message)
    {
        _bannerId = null;
        _hideWhenReady = false;
        _requested = false; // the package removed the failed banner
        Debug.LogWarning($"Banner ad not shown: {message}");
    }

    private static async void ObserveRequest(Task<BannerHandle> request)
    {
        try { await request; }
        catch (Exception) { /* OnBannerError has already been raised. */ }
    }
}
```

Call `BannerManager.Instance.ShowBanner()` when the banner should appear, such as on your main menu, and `BannerManager.Instance.HideBanner()` when it should go. If you hide the banner while it's still loading, the component removes it as soon as it's ready.

{% hint style="warning" %}
**Keep banners away from game controls**

The package reserves the banner's area on screen as soon as you call `ShowBannerAsync`, and that area blocks clicks and taps on your game. For players who don't see ads, the SDK then hides the container by setting it to `display: none`, so it no longer blocks anything. Anchor banners where your game has no buttons or touch controls, such as a menu screen's margin.
{% endhint %}

## Show mid-roll ads between levels

Show Overlay or Video ads at natural breaks, such as after a level ends and before the next one loads. Don't show one when the game first starts, before the player has played anything.

Overlay and Video share a 30-second cooldown, and the SDK enforces it for you. If you call either one during the cooldown, or while another ad is running, `OnError` fires and your game carries on. You don't need your own cooldown timer.

The cooldown starts when VIVERSE accepts a request, even if no ad is returned. For example, if a Video request finds no ad, an Overlay requested right after it is rejected too. Rewarded ads don't use this cooldown. Add this method to `AdBreakManager`.

```csharp
public void ShowMidrollAd(bool video = false)
{
    if (!AdsReady) return;

    var fullscreen = ViverseAdsFullscreenClient.Instance;
    ObserveRequest(video ? fullscreen.ShowVideoAsync() : fullscreen.ShowOverlayAsync());
}
```

Call it from your level flow, for example `AdBreakManager.Instance.ShowMidrollAd();` when a level is complete, then continue loading the next level. This is safe because `AdBreakManager` stays loaded and resumes the game when the ad ends, even if the scene has changed. `OnBreakEnd` passes a `skipped` value for Video if you want to log whether the player skipped.

## Show rewarded ads

A rewarded ad gives the player something in exchange for watching, such as an extra life. The player must start it. Call it only from a button or similar control the player chooses, such as **Watch an ad to continue**, and never autoplay it.

Grant the reward only in `OnRewardGranted`. Don't grant it in `OnBreakEnd`, which doesn't fire when VIVERSE skips the ad.

Reward Video generally pays more than Reward Overlay, but fills less often. To get the most from each request, ask for a Reward Video first, and fall back to a Reward Overlay when the video request fails. `AdBreakManager` already does this in `HandleError`: when a Reward Video fails before the reward is granted, it requests a Reward Overlay. Because the SDK doesn't yet report why a request failed, it falls back on any error.

Add these methods to `AdBreakManager`.

```csharp
// video: true requests a Reward Video first, with a Reward Overlay fallback.
// onFinished runs once, when the player can ask for another ad.
public void ShowRewardedAd(Action grantReward, Action onFinished = null, bool video = true)
{
    if (!AdsReady)
    {
        onFinished?.Invoke();
        return;
    }

    _pendingReward = grantReward;
    _onRewardFinished = onFinished;
    StartRewardWait();

    var fullscreen = ViverseAdsFullscreenClient.Instance;
    ObserveRequest(video ? fullscreen.ShowRewardVideoAsync() : fullscreen.ShowRewardOverlayAsync());
}

private void HandleRewardGranted(FullscreenAdHandle handle, float amount, string type)
{
    if (!IsRewarded(handle)) return;

    var grant = _pendingReward;
    _pendingReward = null; // grant once per ad
    grant?.Invoke();
    if (!_paused) FinishRewardedAd(); // skipped ads have no OnBreakEnd
}

private void FinishRewardedAd()
{
    StopRewardWait();
    var finished = _onRewardFinished;
    _onRewardFinished = null;
    finished?.Invoke();
}

// Some ad blockers stop every event, so don't wait forever for an ad to start.
private void StartRewardWait()
{
    StopRewardWait();
    _rewardWait = StartCoroutine(RewardWait());
}

private void StopRewardWait()
{
    if (_rewardWait != null) StopCoroutine(_rewardWait);
    _rewardWait = null;
}

private IEnumerator RewardWait()
{
    yield return new WaitForSecondsRealtime(AdWaitSeconds);
    _rewardWait = null;
    FinishRewardedAd();
}
```

Connect it to a UI button, and disable the button while a request is in progress. For example, on a Game Over screen:

```csharp
reviveButton.onClick.AddListener(() =>
{
    reviveButton.interactable = false;
    AdBreakManager.Instance.ShowRewardedAd(
        () => player.Revive(),
        () => { if (reviveButton != null) reviveButton.interactable = true; });
});
```

Decide what the reward is in your own game code. Don't rely on the `amount` and `type` arguments of `OnRewardGranted` to set its value.

{% hint style="info" %}
**When `OnRewardGranted` fires**

For Reward Video, `OnRewardGranted` fires when the ad starts playing, not when the video finishes. Players get the reward even if they skip the video.
{% endhint %}

{% hint style="danger" %}
**Don't use rewarded ads for valuable rewards**

`OnRewardGranted` is triggered from your game's web page, so a player can trigger it without watching an ad, for example from the browser's developer tools. Don't tie high-value or tradable rewards to it. If your game has its own server, validate rewards there.
{% endhint %}

## Ad policies

Games that break these rules won't be approved for ads:

* Keep banners in a fixed spot, such as the top, bottom, or side of the screen.
* Don't hide a banner so players never see it, for example by covering it with other UI. A banner doesn't have to stay in view at all times.
* Don't enlarge a banner to cover the whole page.
* Don't encourage players to click ads. For example, don't offer rewards for clicking an ad, or place buttons where players might click an ad by mistake.
* Don't require players to turn off their ad blocker to play.
* Don't set or change ad targeting values. Changing them violates the VIVERSE Ads Terms of Use. See [Ad targeting and privacy](unity-ads.md#ad-targeting-and-privacy).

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

Test in two places. The Editor confirms your game logic, and a WebGL build on VIVERSE confirms real ads.

In the Unity Editor and other non-WebGL targets, `InitAsync` always succeeds and each `Show...Async` call simulates a complete ad: ready, break start, a reward for rewarded formats, then break end. `ShowBannerAsync` raises `OnBannerReady` right away, and `HideBanner` raises `OnBannerClosed`. No ad appears on screen. Use Play mode to check that your game pauses, resumes, and grants rewards in the right places. The Editor doesn't simulate skipped ads, so also check your code against [Players who don't see ads](unity-ads.md#players-who-dont-see-ads).

To see real ads, build for WebGL, [upload your game to VIVERSE](https://docs.viverse.com/standalone-app-publishing/unitywebgl-examples), and open it with the preview in VIVERSE Studio. Then check each item below.

* Banner ads appear at their anchor, at a size that fits the screen, and don't cover game controls.
* Mid-roll ads appear between levels and never at game start.
* A mid-roll ad requested within 30 seconds of the last one raises `OnError`, and the game carries on.
* Gameplay, input, music, and sound effects stop during every ad and resume afterward.
* The game keeps running when an ad fails. To test this, turn on an ad blocker.
* Rewarded ads start only from a player action, and each ad grants its reward once.
* When a Reward Video request fails, a Reward Overlay is requested instead.
* The rewarded ad button is disabled while a request is in progress, and works again afterward.
* The game resumes, with audio, when a mid-roll ad ends after the next scene has loaded.
* A banner that you hide while it's still loading doesn't appear later.
* The game never gets stuck waiting for an event or a task, including when an ad is skipped.

When everything works, submit your game for review before you make it public.

## API reference

These are the members this page uses. All of them are in the `ViverseAdSDK` namespace. Only one ad can show at a time, apart from banner ads.

### ViverseAdsClient

| Member                    | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| `Instance`                | The singleton component in your scene.                        |
| `InitAsync(string appId)` | Initializes the SDK. Returns `Task<bool>`: `true` on success. |
| `IsInitialized`           | `true` after `InitAsync` succeeds.                            |
| `OnInitialized`           | Raised when initialization succeeds.                          |
| `OnInitializeFailed`      | Raised with an error message when initialization fails.       |

### ViverseAdsBannerClient

| Member                                           | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ |
| `Instance`                                       | The singleton component in your scene.           |
| `ShowBannerAsync(BannerOptions)`                 | Requests a banner. Returns `Task<BannerHandle>`. |
| `HideBanner(string bannerId)`                    | Removes a banner.                                |
| `OnBannerReady(string bannerId)`                 | Raised when the banner is showing.               |
| `OnBannerError(string bannerId, string message)` | Raised when the banner fails to load or show.    |
| `OnBannerClosed(string bannerId)`                | Raised when a banner is removed.                 |

`BannerOptions` has four fields: `Size` (default `MediumRectangle_300x250`), `Anchor` (default `Bottom`), `MarginPx`, the gap from the anchor edge in pixels (default `0`), and `ZIndex` (default `9999`). `ShowBannerAsync` completes when the banner is ready, faults when it fails, and never completes when VIVERSE skips the ad, which also hides the banner's container. `BannerHandle.BannerId` is the ID to pass to `HideBanner`.

### ViverseAdsFullscreenClient

| Member                                                           | Description                                                       |
| ---------------------------------------------------------------- | ----------------------------------------------------------------- |
| `Instance`                                                       | The singleton component in your scene.                            |
| `ShowOverlayAsync()`                                             | Requests an Overlay ad. Returns `Task<FullscreenAdHandle>`.       |
| `ShowVideoAsync()`                                               | Requests a Video ad. Returns `Task<FullscreenAdHandle>`.          |
| `ShowRewardOverlayAsync()`                                       | Requests a Reward Overlay ad. Returns `Task<FullscreenAdHandle>`. |
| `ShowRewardVideoAsync()`                                         | Requests a Reward Video ad. Returns `Task<FullscreenAdHandle>`.   |
| `OnReady(FullscreenAdHandle)` | Overlay and Reward Overlay: raised when the ad has loaded. Video and Reward Video: raised when the request is accepted, before an ad has loaded. |
| `OnBreakStart(FullscreenAdHandle)`                               | Raised when the ad starts. Pause your game.                       |
| `OnBreakEnd(FullscreenAdHandle, bool skipped)`                   | Raised when the ad ends. Resume your game.                        |
| `OnRewardGranted(FullscreenAdHandle, float amount, string type)` | Raised when the player earns the reward. Grant it here.           |
| `OnError(FullscreenAdHandle, string message)`                    | Raised when the ad fails or isn't available. Resume your game.    |

For Overlay and Reward Overlay, the `Show...Async` task completes when the ad is ready, faults with an exception when the request fails, and never completes when VIVERSE skips the ad. For Video and Reward Video, the task completes when the request is accepted, including when VIVERSE skips the ad, and later failures arrive only through `OnError`.

`FullscreenAdHandle` has a `RequestId` and a `Format` (`Overlay`, `Video`, `RewardOverlay`, or `RewardVideo`). Events fire for every request, so check `handle.Format` or `handle.RequestId` when you need to tell ads apart.
