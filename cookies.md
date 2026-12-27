---
title: Cookie Notice
slug: cookies
product: Reqas
company: OudyWorks OÜ
lastUpdated: "2026-12-27"
description: Details about cookies, browser storage, reCAPTCHA v3, and analytics technologies used on reqas.io and app.reqas.io.
---

# Reqas Cookie Notice

**Last Updated:** December 27, 2026

This Cookie Notice explains how **Reqas** (`reqas.io` and `app.reqas.io`), operated by **OudyWorks OÜ** (Registry Code `14849503`), uses cookies, browser storage (`localStorage`, `sessionStorage`, `IndexedDB`, and Service Workers), and similar technologies. It supplements the [OudyWorks OÜ Cookie Policy](https://github.com/OudyWorks/legal/blob/main/cookie-policy.md).

## 1. Essential Storage, Authentication & Security (`app.reqas.io`)

When you sign into and use `app.reqas.io`, strictly necessary cookies, browser storage, and security technologies are used:

- **Firebase Authentication & Remote Config (`IndexedDB`):** Maintains your authenticated session, security tokens, and application feature flags.
- **Workspace & Stability Storage (`localStorage` / `sessionStorage`):** Remembers your selected workspace (`reqas_selected_account_id`) and guards against repeated chunk-load refreshes (`reqas_chunk_reload`).
- **UI & Account Preferences (`localStorage`):** Remembers your selected language (`reqas_language`), theme mode (`reqas_theme_mode`), collapsed sidebar state (`reqas_side_nav_collapsed`), dismissed onboarding checklist (`reqas_overview_checklist_dismissed_<accountId>`), and cached LinkedIn profile metadata (`reqas_li_profiles_v1:<accountId>`).
- **Web Push Notifications (Firebase Cloud Messaging):** When enabled, stores a persistent device identifier (`reqas_push_device_id`), prompt dismissal preference (`reqas_push_prompt_dismissed_<accountId>`), and registers the `firebase-messaging-sw.js` service worker to deliver desktop notifications.
- **Google reCAPTCHA v3 (Firebase App Check):** `app.reqas.io` is protected by Google reCAPTCHA v3 via Firebase App Check to prevent automated abuse. Use of reCAPTCHA is subject to the [Google Privacy Policy](https://policies.google.com/privacy) and [Google Terms of Service](https://policies.google.com/terms).

## 2. Analytics, Tag Management & Fonts (`reqas.io`)

- **Google Tag Manager (`GTM-NZ7QMX6`):** Used on the marketing site (`reqas.io`) as a tag management container to manage analytics tags and measure page performance. Non-essential analytics tags are intended to operate on a consent basis where required under EU ePrivacy / GDPR rules.
- **Google Fonts:** The marketing site (`reqas.io`) currently loads the *Varela Round* font from Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`), which sends standard request metadata (including IP address) to Google. We are transitioning to self-hosted fonts to eliminate this external request.
- **Server-Side Telemetry (Cookieless):** Reqas backend Cloud Functions send aggregate workspace-level events to Google Analytics 4 via Measurement Protocol without using browser cookies or end-customer PII.

## 3. Summary Table

| Technology / Key | Domain | Category | Purpose | Duration |
| --- | --- | --- | --- | --- |
| Firebase Auth (`IndexedDB`) | `app.reqas.io` | Strictly Necessary | Maintain signed-in authentication session | Until sign-out / expiry |
| Firebase Remote Config (`IndexedDB`) | `app.reqas.io` | Strictly Necessary | Cache app feature flags and installation token | Persistent until cleared |
| Google reCAPTCHA v3 (App Check) | `app.reqas.io` | Strictly Necessary (Security) | Bot and abuse protection for API calls | Per Google policy |
| `reqas_selected_account_id` | `app.reqas.io` | Strictly Necessary | Remember active workspace across tabs | Persistent / Session |
| `reqas_chunk_reload` | `app.reqas.io` | Strictly Necessary | Prevent infinite reload loops on app updates | Session |
| `reqas_language` | `app.reqas.io` | Preferences | Persist chosen UI language | Persistent |
| `reqas_theme_mode` | `app.reqas.io` | Preferences | Persist light/dark/system theme choice | Persistent |
| `reqas_side_nav_collapsed` | `app.reqas.io` | Preferences | Persist sidebar collapse state | Persistent |
| `reqas_overview_checklist_dismissed_<accountId>` | `app.reqas.io` | Preferences | Hide dismissed onboarding checklist | Persistent |
| `reqas_li_profiles_v1:<accountId>` | `app.reqas.io` | Preferences / Cache | Cache LinkedIn profile display details locally | Persistent until cleared |
| `reqas_push_device_id`, `reqas_push_prompt_dismissed_<accountId>`, `firebase-messaging-sw.js` | `app.reqas.io` | Functional / Notifications | Support opt-in browser push notifications | Persistent until cleared |
| Google Tag Manager (`GTM-NZ7QMX6`) & analytics tags | `reqas.io` | Analytics | Measure marketing site traffic & performance | Per tag / consent |

## 4. Managing Your Preferences

You can block, restrict, or clear cookies and browser storage at any time through your browser settings. Blocking strictly necessary storage may prevent you from signing in or using `app.reqas.io` reliably.

## 5. Contact

For questions about cookies, browser storage, or tracking technologies, email [privacy@oudy.works](mailto:privacy@oudy.works).
