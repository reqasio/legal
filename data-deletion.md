---
title: Data Deletion Instructions
slug: data-deletion
product: Reqas
company: OudyWorks OÜ
lastUpdated: "2026-12-27"
description: Step-by-step instructions to disconnect integrations, revoke API/MCP access, check deletion status, and delete your data from Reqas.
---

# User Data Deletion Instructions

**Last Updated:** December 27, 2026

This page explains how to revoke permissions and request permanent deletion of your data from **Reqas** (`reqas.io` / `app.reqas.io`), operated by **OudyWorks OÜ** (Registry Code `14849503`). These instructions supplement the [OudyWorks OÜ Data Deletion Policy](https://github.com/OudyWorks/legal/blob/main/data-deletion.md).

## Option 1: Disconnect Channels & Revoke Access Directly

1. Sign in to [app.reqas.io](https://app.reqas.io).
2. Depending on what you want to remove:
   - **Connected Channels & Commerce Stores:** Open **Integrations** in the main navigation and disconnect the integration (e.g., Facebook, Instagram, WhatsApp, Threads, TikTok, Google Business Profile, LinkedIn, LINE, Shopify, Storeep, WooCommerce, etc.).
   - **External AI / MCP Apps:** Open **Settings → Connected Apps** and revoke any authorized OAuth 2.1 / MCP client.
   - **API Keys & Outbound Webhooks:** Open **Settings → Developer** to revoke API keys or delete outbound webhook subscriptions.
3. You may also revoke Reqas's access directly inside your third-party account settings:
   - **Meta (Facebook / Instagram / Threads):** Settings & Privacy → Business Integrations → Remove **Reqas**. Meta also invokes Reqas's automated **Data Deletion Callback**, which issues a confirmation code and tracking link at [https://app.reqas.io/deletion](https://app.reqas.io/deletion) (`https://app.reqas.io/deletion?id=<confirmation_code>`).
   - **Google:** [myaccount.google.com/permissions](https://myaccount.google.com/permissions) → Remove **Reqas**.
   - **TikTok:** Settings → Security & Permissions → Apps and services permissions → Remove **Reqas**.
   - **LinkedIn:** Settings & Privacy → Data privacy → Permitted services → Remove **Reqas**.
   - **LINE:** Manage your linked channel / Messaging API webhook inside the LINE Developers Console.
   - **Shopify:** Shopify Admin → Apps → **Reqas** → Uninstall. Upon receiving Shopify's `app/uninstalled` webhook, Reqas releases the store claim and deletes Shopify OAuth credentials from Secret Manager. Mandatory GDPR webhooks (`shop/redact`, `customers/redact`, and `customers/data_request`) are processed automatically when sent by Shopify.
   - **Storeep:** Storeep Dashboard → Apps → Installed → **reqas** → **Uninstall**. Upon receiving Storeep's `app-uninstalled` webhook (or when you disconnect in Reqas), Reqas immediately deletes the store's OAuth tokens, synced Storeep orders, Storeep customer identities, Storeep conversation links, and any `Contacts` records with no remaining identity or conversation on another connected channel. Customer erasure requests sent via Storeep's `customer-redact` webhook are processed immediately the same way.
   - **Other Commerce Platforms & Marketplaces** (BigCommerce, Lazada, Tokopedia / TikTok Shop, WooCommerce, PrestaShop, Magento, etc.): Uninstall or revoke the Reqas app/API key inside the platform's admin dashboard.

## Option 2: Request Complete Workspace or Personal Data Deletion

To permanently delete your Reqas account, workspace, stored messages/comments/reviews, or any personal data obtained via connected APIs:

1. Send an email to **[privacy@oudy.works](mailto:privacy@oudy.works)** with the subject line **`Reqas Data Deletion Request`**.
2. Include:
   - Your Reqas account email address (or workspace name / ID).
   - If you are an end customer of a business using Reqas, include the platform handle, phone number, or email address associated with your inquiry and the name of the business if known.
3. We will verify your identity and delete eligible data promptly — within **30 days** under normal circumstances (or with notice if a GDPR Article 12(3) extension applies) — sending you confirmation once complete.

> **End-Customer Requests:** For end-customer data ingested from a merchant's connected channels, that business workspace acts as the **Data Controller** and OudyWorks OÜ acts as the **Data Processor**. Where appropriate, we may coordinate your request directly with the relevant business workspace to ensure complete erasure.

## What Gets Deleted

Upon completing a deletion request, we permanently remove from active systems:

- OAuth access tokens, refresh tokens, API keys, webhook secrets, and provider credentials for disconnected channels (Google Cloud Secret Manager).
- Account profile details, workspace memberships, and custom Auth claims.
- Synced conversations, messages, comments, reviews, mentions, orders, and customer contact records associated with your workspace.
- Uploaded files and message attachments in Cloud Storage (`account-reqas-io` bucket), uploaded FAQ / knowledge base files, and AI agent configurations.
- Web push notification tokens, issued REST API keys, MCP OAuth tokens, and Biolink (`fin.ma`) credentials.

**Automatic Cache & Log Expiration:**

- **Shortlink Edge Cache (`l.reqas.io`):** Cached redirect entries in Cloudflare KV expire automatically after up to **7 days**.
- **Operational & Webhook Logs:** Short-lived webhook deduplication keys and diagnostic/security logs expire automatically within **30 days**.
- **Legal Exceptions & Backups:** Narrow accounting/tax records may be retained where required by law (7 years under the Estonian Accounting Act), and residual encrypted backups cycle out automatically on a rolling schedule.

## Contact

If you have questions about data deletion or privacy compliance, contact **[privacy@oudy.works](mailto:privacy@oudy.works)**.
