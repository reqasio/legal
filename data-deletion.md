---
title: Data Deletion Instructions
slug: data-deletion
product: Reqas
company: OudyWorks OÜ
lastUpdated: "2026-12-26"
description: Step-by-step instructions to disconnect integrations and delete your data from Reqas.
---

# User Data Deletion Instructions

**Last Updated:** December 26, 2026

This page explains how to revoke permissions and request permanent deletion of your data from **Reqas** (`reqas.io` / `app.reqas.io`), operated by **OudyWorks OÜ**. These instructions also supplement the [OudyWorks OÜ Data Deletion Policy](https://github.com/OudyWorks/legal/blob/main/data-deletion.md).

## Option 1: Disconnect Channels & Revoke Access Directly

1. Sign in to [app.reqas.io](https://app.reqas.io).
2. Navigate to **Settings → Integrations** (or **Connected Apps**).
3. Disconnect the integration you wish to remove (e.g., Facebook, Instagram, WhatsApp, Threads, TikTok, Google Business, Shopify, Storeep, or other connected platforms).
4. You may also revoke Reqas's access directly inside your third-party account settings:
   - **Meta (Facebook / Instagram):** Settings & Privacy → Business Integrations → Remove **Reqas**.
   - **Google:** [myaccount.google.com/permissions](https://myaccount.google.com/permissions) → Remove **Reqas**.
   - **TikTok:** Settings → Security & Permissions → Apps and services permissions → Remove **Reqas**.
   - **Storeep:** Storeep Dashboard → Apps → Installed → **reqas** → **Uninstall**. Upon receiving Storeep's `app-uninstalled` webhook (or when you disconnect in Reqas), Reqas immediately deletes the store's OAuth tokens, synced Storeep orders, Storeep customer identities, Storeep conversation links, and any `Contacts` records with no remaining identity or conversation on another connected channel. Customer erasure requests sent via Storeep's `customer-redact` webhook are processed immediately the same way.

## Option 2: Request Complete Workspace or Personal Data Deletion

To permanently delete your Reqas account, workspace, stored messages/comments/reviews, or any personal data obtained via connected APIs:

1. Send an email to **[privacy@oudy.works](mailto:privacy@oudy.works)** with the subject line **`Reqas Data Deletion Request`**.
2. Include:
   - Your Reqas account email address (or workspace name / ID).
   - If you are an end customer of a business using Reqas, include the platform handle, phone number, or email address associated with your inquiry and the name of the business if known.
3. We will verify your identity and delete eligible data promptly — typically within **30 days** — sending you confirmation once complete.

## What Gets Deleted

Upon completing a deletion request, we permanently remove:

- OAuth access tokens, refresh tokens, and provider credentials for disconnected channels.
- Account profile details and workspace memberships.
- Synced conversations, messages, comments, reviews, mentions, and customer contact records associated with your workspace (subject to narrow legal/accounting retention exceptions).

## Contact

If you have questions about data deletion or privacy compliance, contact **[privacy@oudy.works](mailto:privacy@oudy.works)**.
