---
layout: default
title: "Privacy Policy - Pocawall"
permalink: /pocawall/privacy
---

# Privacy Policy

**Last updated: November 20, 2026**

> **TODO (product owner):** Draft, not published. Every line marked TODO states something that could not be verified in the app code yet. Confirm or correct each one, replace it with the proposed text (or delete it), and remove this line before the page goes live.

VGL Studio ("we", "our", or "us") is committed to protecting your privacy. This Privacy Policy explains how we collect, use, and safeguard your information when you use the Pocawall mobile application for Android ("App"), which lets you design your own lock screen and home screen wallpapers. This App is provided as a free service and is supported by advertising.

## Your Photos and Designs

Pocawall is built so that your photos and designs stay on your device.

- **No account.** The App has no sign-up or sign-in. We do not ask for your name, email address, or phone number.
- **Nothing is uploaded to us.** We do not run a server that receives your content, and the App does not upload your photos or designs to us or to any third party. We cannot see them.

> **TODO (product owner):** Photo Picker and camera are not in the code yet (the editor is planned in proposal section 5; the merged manifest has no CAMERA permission). Proposed text: "**Choosing photos.** You add photos through Android's system photo picker. The App does not ask for permission to read your photo library and only receives the photos you pick. **Taking photos.** If you choose to take a photo, the camera is used only at that moment, and the photo is used in your design on your device." Also confirm whether the camera opens through the system camera app (no permission needed) or inside the App (CAMERA permission, which must then be added under Permissions).

> **TODO (product owner):** Saved designs and drafts are not in the code yet (My Designs and auto-saved drafts are planned in proposal section 5). Proposed text: "**Your designs.** Your designs, including automatically saved drafts and the photos placed in them, are stored only in the App's private storage on your device. You can delete a design in My Designs, and uninstalling the App removes them."

> **TODO (product owner):** Saving, sharing and setting a wallpaper are not in the code yet (export is planned in proposal section 5: PNG, GIF, MP4 and live wallpaper). Proposed text: "**Using your designs.** When you set a design as your wallpaper, the App applies it through Android's wallpaper service on your device. When you download a design, it is saved to your device's gallery. When you tap Share, the App opens the Android share sheet; the image or video goes only to the app or contact **you** choose, and what happens next is governed by that app's own policy." Confirm whether saving to the gallery needs a storage permission on Android 8 and 9 (the App supports Android 8.0 and later), and whether a live wallpaper is offered.

## Content Downloaded by the App

The templates, stickers, frames, fonts, and other design content of the App are **downloaded** from a static file server operated for the App (Cloudflare R2) over an encrypted (HTTPS) connection. Downloaded files are kept on your device so they open faster next time. These downloads only fetch files; the App does not send your photos or designs to that server. Like any web request, the request reaches the server together with your IP address and basic technical details, which the server needs to answer.

The App needs an internet connection to work. When there is no connection, the App shows a message and lets you try again.

## Information Stored on Your Device

The App keeps the following on your device:

- Settings the App needs to run, such as whether you have opened the App before and how many full-screen ads have been shown (used to space out ads).
- The choices you make in the ad consent form, stored on your device by Google's consent tool.
- Copies of the design content the App has downloaded.

> **TODO (product owner):** Not in the code yet: chosen language and onboarding-completed flag (onboarding planned), saved designs, and unlocked premium items (premium planned for the fourth build stage, proposal section 5 and open question 8). Proposed addition to the list above: "Your chosen language and whether you have finished the introduction. Your designs and drafts. The premium items you have unlocked."

Android's automatic cloud backup is turned off for the App, so this information is not copied to your Google account backup. Clearing the App's data or uninstalling the App removes it from your device.

## Permissions

The App does not ask for access to your contacts, microphone, or location. It uses only the following permissions, which Android grants at installation:

- **Internet and network state:** to download design content, load ads, send analytics and diagnostics, and tell you when the connection is lost.
- **Advertising ID and Android advertising features:** used by the advertising and measurement services described below. See "Advertising".
- **Install referrer:** lets the measurement services learn how the App was installed, for example from which ad campaign.
- **Wake lock, foreground service, and vibrate:** added by the Firebase and advertising libraries for their background work. The App does not use them to read your personal data.

> **TODO (product owner):** The merged manifest has no camera and no set-wallpaper permission yet. When those features ship, add: "**Set wallpaper:** to apply your design as your home screen or lock screen wallpaper." and, only if the camera is used inside the App: "**Camera:** used only when you choose to take a photo." Add any storage permission needed for saving on older Android versions.

## Information We Collect

When you use the App, limited technical information is collected automatically through the services listed below:

- **Device and app information:** device model, operating system and version, app version, language, country or region, your device's advertising ID (subject to your choices, see "Advertising"), the identifier Firebase generates for the App on your device (Firebase installation ID / app instance ID), and identifiers that the advertising and measurement partners use for the App. Your IP address is used by these services to deliver data and to work out an approximate region.
- **Usage data:** in-app events such as opening and loading the App, and events about the ads you see and interact with (for example impressions, clicks, and ad revenue).
- **Diagnostics:** crash reports and error information, with a short log of recent technical events in the App (for example ad loading or network status). These reports do not include your photos or designs.

> **TODO (product owner):** The analytics events for features (for example view template, use template, open editor, export, set wallpaper, save design, search) are only proposed (proposal section 9, open question 11) and not chosen yet. When the list is final, add: "and the features you use, such as which template you open, exporting, or setting a wallpaper."

We do not collect your name, email address, phone number, or precise location. We do not collect information that identifies you unless you contact us yourself (for example, by email).

## How We Use the Information

- To provide, operate, and maintain the App, including downloading design content
- To show ads, measure how they perform, and limit how often they appear, so the App stays free
- To measure where installs come from and how much revenue ads bring
- To understand how the App is used and to improve it
- To find and fix crashes and technical issues
- To change settings and turn features or ad placements on or off remotely

## Advertising

The App shows ads through **Google AdMob**. AdMob uses mediation, which means an ad may be provided by one of these ad networks: **AppLovin, Meta Audience Network, DT Exchange (Digital Turbine), InMobi, ironSource (Unity), Mintegral, Moloco, Pangle, and Unity Ads**. The App can also load ads through **AppLovin MAX**, AppLovin's mediation platform, which may in turn request ads from Google. Ads may appear as banners, as native ads within screens, as full-screen ads (interstitial and app open ads), and as rewarded ads.

A rewarded ad is shown only when you choose to watch it: the App first asks you in a dialog, and you can say no.

> **TODO (product owner):** Premium items are not in the code yet (planned for the fourth build stage, proposal section 5 and open question 8). Proposed text: "In Pocawall, rewarded ads are used only to unlock optional premium templates, frames, and sticker packs. Saving, exporting, and setting a wallpaper never require watching an ad."

These services may use your advertising ID, IP address, device information, an approximate location derived from your IP address, and information about the ads you see and interact with, to deliver ads, measure them, prevent fraud, and, where you allow it, show ads based on your interests. Each network operates under its own privacy policy (see "Third-Party Services").

**Consent.** If you are in a region where consent is required, such as the European Economic Area (EEA) and the United Kingdom, the App shows Google's consent form (the Google User Messaging Platform) and starts the advertising services only after this consent step. Your choices are passed to Google and to the ad networks above, which read them from the consent form.

> **TODO (product owner):** The "Privacy settings" entry exists in the ads module (it appears only when Google's consent tool requires it), but the Settings screen is not built yet (planned in proposal section 5; ADR-0045 section 3.5 says each app places it in Settings). Note that the label in the code is "Privacy settings", not "Privacy options". Proposed text: "You can change your choices at any time from **Settings > Privacy settings** in the App."

> **TODO (product owner):** Confirm in the AdMob console (Privacy & messaging) that the EEA/UK consent message is published for Pocawall, and decide whether to enable the message for US state privacy laws; if you do, add how US users can opt out here. Also keep the consent shortcut off: if the build switch and the remote key `is_enable_consent_shortcut` are ever both turned on, ads may load before the consent form has answered, and the sentence "starts the advertising services only after this consent step" must be revised.

You can also reset or delete your advertising ID, or opt out of personalized ads, in your device's settings. For more information on how Google uses data from apps that show its ads, see [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites).

## Analytics, Measurement, and Diagnostics

- **Google Analytics for Firebase** records the usage events described above and may collect your advertising ID. In regions where consent is required, it reads the choices you make in the consent form.
- **Firebase Crashlytics** collects crash reports and the related diagnostics.
- **Firebase Remote Config** lets us change settings and turn features or ad placements on or off without an app update.
- **AppsFlyer** measures where installs come from and the revenue that ads bring. It receives your advertising ID, information about how the App was installed, device and app information, your IP address, and events about the ads shown in the App. We do not send AppsFlyer your name, email address, any text you type, or a user ID. It reads the choices you make in the consent form.

## Third-Party Services

The App uses the following services, which may process the information described above under their own privacy policies:

- **Google Play Services** — core Android functionality — [Privacy Policy](https://policies.google.com/privacy)
- **Google AdMob and Google User Messaging Platform** — advertising and consent — [Privacy Policy](https://policies.google.com/privacy)
- **AppLovin, including AppLovin MAX** — advertising — [Privacy Policy](https://legal.applovin.com/privacy/)
- **Meta Audience Network** — advertising — [Privacy Policy](https://www.facebook.com/privacy/policy/)
- **DT Exchange (Digital Turbine)** — advertising — [Privacy Policy](https://www.digitalturbine.com/legal/privacy-policy)
- **InMobi** — advertising — [Privacy Policy](https://advertising.inmobi.com/privacy-policy)
- **ironSource (Unity)** — advertising — [Privacy Policy](https://unity.com/legal/privacy-policy)
- **Mintegral** — advertising — [Privacy Policy](https://www.mintegral.com/en/privacy)
- **Moloco** — advertising — [Privacy Policy](https://www.moloco.com/terms-and-policies/privacy-portal)
- **Pangle** — advertising — [Privacy Policy](https://www.pangleglobal.com/privacy/enduser-en)
- **Unity Ads** — advertising — [Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy)
- **Google Analytics for Firebase** — usage analytics — [Privacy Policy](https://firebase.google.com/support/privacy)
- **Firebase Crashlytics** — crash and diagnostics reporting — [Privacy Policy](https://firebase.google.com/support/privacy)
- **Firebase Remote Config** — remote configuration — [Privacy Policy](https://firebase.google.com/support/privacy)
- **AppsFlyer** — install and ad revenue measurement — [Privacy Policy](https://www.appsflyer.com/legal/services-privacy-policy/)
- **Cloudflare R2** — hosting of the design content the App downloads — [Privacy Policy](https://www.cloudflare.com/privacypolicy/)

> **TODO (product owner):** The code includes the adapters for all nine AdMob networks above and the AppLovin MAX SDK, but which networks actually serve ads depends on the AdMob mediation groups and on whether the release build is given a MAX SDK key. Before publishing, check both consoles and remove any network that is not enabled for Pocawall.

We do not sell your information for money. The advertising and measurement services above receive the information described in this policy directly from the App, for the purposes described here.

## Data Retention

Information collected by the services above is kept by those services for a limited period under their own retention settings and policies. Everything you create in the App stays on your device until you delete it or uninstall the App.

## Your Rights and Choices

- **Ad consent:** change the choices you made in the consent form at any time (see "Advertising").
- **Advertising ID:** reset or delete it, or opt out of personalized ads, in your device's settings.
- **Your content and data on the device:** clear the App's data in your device settings, or uninstall the App, to remove everything the App stores on your device.

The App has no accounts, so there is no profile on our servers to delete. Depending on where you live, you may have the right to access, correct, or delete your personal data, or to object to its processing. Because analytics, advertising, and crash data are not linked to your name or email, we cannot always tell which data is yours; if you would like to ask about or request deletion of data connected to your device, please contact us at [vgldream01@gmail.com](mailto:vgldream01@gmail.com).

## Children's Privacy

The App is intended for users aged 13 and older and is not directed to children under the age of 13. We do not knowingly collect personal information from children under 13. If you believe we have inadvertently collected information from a child, please contact us so we can promptly delete it.

> **TODO (product owner):** The App is open to users aged 13 to 15, but in some EEA countries the age at which a person can give consent to data processing on their own is up to 16. Proposal open question 14 leaves this to the ads spec, which does not cover it yet. Decide how ads and analytics treat these users, then describe it here.

## Data Security

We implement standard security measures to protect your information. Downloads and data sent to Firebase and to the other services travel over encrypted (HTTPS) connections. Your photos and designs stay on your device.

## Changes to This Policy

We may update this Privacy Policy from time to time. Any changes will be reflected on this page with an updated "Last updated" date. We encourage you to review this policy periodically.

## Contact Us

If you have any questions or concerns about this Privacy Policy, please contact us at: [vgldream01@gmail.com](mailto:vgldream01@gmail.com)
