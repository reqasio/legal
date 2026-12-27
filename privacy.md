---
title: Privacy Policy
slug: privacy
product: Reqas
company: OudyWorks OÜ
lastUpdated: "2026-12-27"
description: How Reqas (operated by OudyWorks OÜ) collects, processes, and protects personal data across connected messaging and commerce channels.
---

# Reqas Privacy Policy

**Last Updated:** December 27, 2026

**Reqas** ([https://reqas.io](https://reqas.io), [https://app.reqas.io](https://app.reqas.io)) is a unified customer communication and commerce support platform owned and operated by **OudyWorks OÜ** ("**OudyWorks**", "**we**", "**us**", or "**our**").

This Privacy Policy supplements the [OudyWorks OÜ Privacy Policy](https://github.com/OudyWorks/legal/blob/main/privacy-policy.md) with details specific to Reqas and its third-party platform integrations.

## 1. Data Controller & Operator

**OudyWorks OÜ**
Registry Code: `14849503` (Estonian Commercial Register)
Lasnamäe linnaosa, Sepapaja tn 6
Tallinn, Harju 15551, Estonia
Privacy Contact: [privacy@oudy.works](mailto:privacy@oudy.works)
Reqas Inquiries: [reqas@oudy.works](mailto:reqas@oudy.works)
General Company Inquiries: [business@oudy.works](mailto:business@oudy.works)

## 2. Information Reqas Processes

### 2.1 Account & Workspace Information
When you register or request early access to Reqas, we collect your name, email address, authentication metadata (including Google or Facebook login identifiers if used), workspace name, team member roles, and preferences.

### 2.2 Connected Channel & Commerce Data
When a workspace administrator connects third-party platforms to Reqas, we process data authorized via OAuth or API credentials, including, as made available:

- **Messaging & Social Platforms:** Facebook, Instagram, WhatsApp (Meta Cloud API and optional beta OpenWA bridge), Threads, TikTok, LinkedIn, Google Business Profile, LINE, Telegram, and Zalo (as well as upcoming channels such as Twitter / X, SMS, and Phone as made available).
- **Commerce & Marketplaces:** Shopify, WooCommerce, PrestaShop, Magento, Tokopedia (TikTok Shop), Lazada, Shopee, BigCommerce, AliExpress, YouCan, Lightfunnels, Todify, Storeino, Storeep, Odoo, EasyOrders, and xPage.

This data may include messages, public comments, mentions, reviews, attachments, customer profile identifiers (names, handles, avatars, email addresses, phone numbers), order summaries, draft orders, shipping addresses, fulfillment status, and support tickets.

### 2.3 OAuth Tokens & Credentials
Access tokens, refresh tokens, webhook signing secrets, and API keys required to sync connected channels are stored securely using encrypted cloud secrets management (Google Cloud Secret Manager) and are never exposed in client-side code.

### 2.4 Shortlinks, Biolinks, Affiliates & Attribution
- **Shortlinks (`l.reqas.io`):** When workspace link tracking is enabled, outbound URLs rewritten via `l.reqas.io` are routed through Cloudflare Workers with a 7-day edge KV cache (`TTL_SECONDS: 604800`). Clicking a shortlink records click counts and basic request/attribution metadata, and may append attribution parameters (`reqas_sid`, `reqas_post`, `reqas_rule`, `reqas_ch`, `reqas_bl`) to destination URLs so engagement and order conversions can be reported inside your workspace.
- **Biolinks (`fin.ma`):** When a workspace enables the optional Biolinks app, Reqas provisions and manages link-in-bio pages and reads page analytics through Finma (`api.fin.ma`).
- **Affiliate Links:** When enabled, Reqas rewrites outbound product links using the affiliate IDs and domain rules configured by the workspace administrator.

### 2.5 Technical, Push & Telemetry Data
We automatically process standard diagnostic logs, IP addresses, browser/device information, webhook delivery logs, and security events to maintain reliability and prevent abuse:

- **Web Push Notifications (FCM):** If a workspace user opts in to browser notifications, Firebase Cloud Messaging stores a push subscription token and a persistent device identifier (`reqas_push_device_id`).
- **Abuse Prevention (Firebase App Check / reCAPTCHA v3):** `app.reqas.io` uses Firebase App Check backed by Google reCAPTCHA v3 to verify legitimate client traffic and protect backend APIs.
- **Product Telemetry (Server-Side GA4):** Cloud Functions emit aggregate workspace-level events (`account_created`, `account_deleted`, `message_in`, `message_out`, `ticket_created`) to Google Analytics 4 via Measurement Protocol using the workspace ID (`accountId`) as the client identifier — no message contents or end-customer PII are included in these events.

### 2.6 AI Features & Optional Clinical Intake
- **Google Gemini API:** When workspace administrators enable optional AI agents, suggested review replies, automation generation, or FAQ knowledge-base features, relevant prompt context (such as conversation history, review text, FAQs, or commerce summaries) is transmitted to the Google Gemini API (`generativelanguage.googleapis.com`) to generate responses on your behalf. We do not sell this data or use it for advertising networks. On paid Google Gemini API tiers, API prompts and responses are not used by Google to train its foundation models.
- **Optional Clinical Intake Tool (`clinicIntake`):** If a workspace enables the optional `clinicIntake` AI tool, symptom search terms may be queried against the U.S. National Library of Medicine **NIH Clinical Tables API** (`clinicaltables.nlm.nih.gov`) for ICD-10-CM codes and structured intake questions (OPQRST). Reqas is **not** a HIPAA-certified medical record system and does **not** enter into a HIPAA Business Associate Agreement (BAA) unless separately executed in writing. Where a business customer processes health or other special category data (GDPR Article 9), that business customer (as Data Controller) is solely responsible for obtaining explicit consent and meeting all applicable healthcare and privacy obligations.

### 2.7 Public REST API, Outbound Webhooks & MCP Server
Reqas exposes a tenant-scoped **Public REST API** (`api.reqas.io`), workspace-configured **outbound webhooks**, and a **Model Context Protocol (MCP) Server** (`mcp.reqas.io`, using OAuth 2.1). When a workspace administrator issues API keys, registers webhook URLs, or authorizes external AI/MCP clients, data accessed or transmitted through those interfaces is shared strictly under the workspace administrator's instruction and is governed by the receiving third party's terms and privacy policy.

## 3. Role Under Data Protection Law

- For **workspace accounts, billing, support inquiries, and website visitors**, OudyWorks OÜ acts as the **Data Controller**.
- For **end-customer messages, comments, reviews, and orders** ingested from channels connected by a business customer, that business customer acts as the **Data Controller** and OudyWorks OÜ acts as the **Data Processor** processing data solely on the customer's behalf to deliver Reqas.

Processor engagements are governed by the [OudyWorks Data Processing Agreement (DPA)](https://github.com/OudyWorks/legal/blob/main/dpa.md).

## 4. How We Use Information

We use the information processed through Reqas to:

1. Synchronize inbound messages, comments, mentions, reviews, and orders into a unified multi-tenant inbox.
2. Send replies, reactions, comment moderation actions, and support ticket updates on your behalf.
3. Provide optional workflow automations, shortlink/biolink attribution, and AI-assisted reply features configured by your workspace.
4. Authenticate users, enforce tenant isolation and access controls, prevent abuse, and secure our APIs.
5. Operate, debug, and improve Reqas.

We **do not sell** personal data or third-party platform user data, and we do not use connected channel content for advertising networks.

## 5. Third-Party Platform Compliance

Reqas adheres to applicable developer and platform policies for connected providers, including Meta (Facebook, Instagram, WhatsApp, Threads), Google Business Profile, TikTok, Shopify, Storeep, and other supported platforms. Data retrieved from these APIs is used strictly to provide the inbox, moderation, support, and commerce features requested by the workspace owner.

### 5.1 Storeep Integration Data, Retention & Erasure

- **Data received from Storeep:** Store profile metadata (`store:read`: store ID, name, storefront URL, time zone, markets/currency, and custom order statuses), on-demand product catalog details (`products:read`), customer records (`customers:read`: customer ID, name, email, phone/WhatsApp, order count, and lifetime value), order records and status/note updates (`orders:read`, `orders:write`: order ID/number, status, payment status, totals, items, shipping address, order notes, and UTM/recovery metadata), as well as signed webhook events (`order-created`, `order-updated`, `checkout-abandoned`, `app-uninstalled`, `customer-redact`) and dashboard UI Extension requests.
- **How long we keep it:** Encrypted Storeep OAuth tokens (stored in Google Cloud Secret Manager) and synced Storeep store metadata, orders, Storeep customer identities, and Storeep-sourced contacts are retained **only while the Storeep store remains connected to the merchant's Reqas workspace** (or until an earlier erasure request or workspace deletion). Live product catalog lookups and un-synced order queries are fetched on demand and are not retained after disconnection. Short-lived webhook deduplication keys and operational security logs expire automatically within **30 days**.
- **What we delete on uninstall, disconnect, or erasure request:**
  - **On app uninstall (`app-uninstalled` webhook) or workspace disconnect:** Reqas immediately deletes the store's OAuth access and refresh tokens from Secret Manager, deletes the Storeep integration record and store claim, deletes all synced Storeep orders and Storeep customer identities belonging to that store, clears Storeep conversation-to-customer links, and deletes any customer `Contacts` record that has no remaining identity or conversation on another connected channel.
  - **On customer erasure (`customer-redact` webhook) or privacy request ([privacy@oudy.works](mailto:privacy@oudy.works)):** Reqas immediately deletes the customer's synced Storeep orders, deletes their Storeep identity record, and deletes their `Contacts` record if no other connected channel identity or conversation remains.

### 5.2 Google API Services User Data Policy (Limited Use)

Reqas connects to Google Business Profile using OAuth scopes `https://www.googleapis.com/auth/business.manage` and `https://www.googleapis.com/auth/plus.business.manage` solely to display and reply to business reviews requested by the workspace owner.

Reqas's use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the **Limited Use** requirements. Specifically, Google user data is **not** sold, **not** used for targeted advertising, and **not** used to develop, improve, or train generalized AI/ML models.

### 5.3 Shopify GDPR & Uninstall Compliance

Reqas handles Shopify's mandatory lifecycle and GDPR webhooks automatically via authenticated Pub/Sub handlers:

- **`app/uninstalled`:** Releases the store claim, resets the integration status, and deletes Shopify OAuth credentials from Secret Manager.
- **`app/scopes_update`:** Updates the workspace's recorded granted Shopify scopes.
- **`shop/redact`:** Deletes the Shopify integration record, releases its store claim, and deletes associated Shopify secrets from Secret Manager.
- **`customers/redact` & `customers/data_request`:** Processed for the matching workspace to erase requested Shopify customer/order records or fulfill data access requests.

### 5.4 Meta Platform & Data Deletion Callback

Reqas implements Meta's automated **Data Deletion Callback** for Facebook, Instagram, and Threads apps. When a user removes Reqas or initiates a data deletion request through Meta, Meta sends a cryptographically signed request to Reqas. Reqas logs a `dataDeletionRequests` record, returns a unique confirmation code, and provides a live status lookup page at [https://app.reqas.io/deletion](https://app.reqas.io/deletion) (`https://app.reqas.io/deletion?id=<confirmation_code>`).

## 6. Sub-Processors & Infrastructure

Reqas's primary cloud backend (Cloud Functions, Firestore, and storage infrastructure) runs in the **`europe-west1` (Belgium, EU)** region. We engage the following sub-processors subject to contractual confidentiality and data protection commitments:

| Sub-Processor | Purpose | Region / Transfer Safeguard | Applicability |
| --- | --- | --- | --- |
| **Google Cloud Platform / Firebase** | Hosting, Firestore, Realtime Database, Auth, Cloud Functions, Cloud Tasks, Cloud Storage, Secret Manager, FCM, Remote Config, App Check (reCAPTCHA v3) | `europe-west1` (Belgium, EU); EU–U.S. DPF / SCCs where applicable | Always |
| **Google Gemini API** | AI reply generation, suggested review replies, automation generation, and FAQ embeddings | Google Cloud; EU–U.S. DPF / SCCs | When AI features are enabled |
| **Cloudflare, Inc.** | Edge routing and KV cache (7-day TTL) for `l.reqas.io` shortlinks | Global edge; EU–U.S. DPF / SCCs | When shortlinks / link tracking are enabled |
| **Finma** (`api.fin.ma`) | Biolink page hosting and attribution analytics | External API | When Biolinks app is enabled |
| **Google Analytics / Tag Manager** | Marketing analytics on `reqas.io` (`GTM-NZ7QMX6`) and server-side workspace-ID GA4 telemetry | Google; EU–U.S. DPF / SCCs | Marketing site & workspace telemetry |
| **U.S. National Library of Medicine (NIH Clinical Tables API)** | Stateless ICD-10-CM symptom lookup (`clinicaltables.nlm.nih.gov`) | United States | Only when AI `clinicIntake` tool is enabled |

## 7. Data Security

We protect workspace and customer data using TLS encryption in transit, encryption at rest for cloud databases and object storage, encrypted secret management (Google Cloud Secret Manager) for all provider tokens and API keys, multi-tenant logical isolation via Firebase Auth custom claims and Firestore Security Rules, webhook cryptographic signature verification, and abuse protection via Firebase App Check (Google reCAPTCHA v3).

## 8. Data Retention & Deletion

- **Active Workspace Data:** Retained only while your account remains active or as needed to provide the Services.
- **Operational, Diagnostic & Webhook Logs:** Automatically expire within **30 days** unless needed to investigate a security incident or legal claim.
- **Shortlink Edge Cache (`l.reqas.io`):** Cached destination URLs and attribution parameters expire in Cloudflare KV after up to **7 days** (`TTL_SECONDS: 604800`).
- **Disconnection & Erasure:** When you disconnect a channel, uninstall an app (such as Storeep or Shopify), or submit a verified deletion request, associated tokens and data are revoked and removed in accordance with our [Data Deletion Instructions](https://reqas.io/data-deletion/) and the [OudyWorks Data Deletion Policy](https://github.com/OudyWorks/legal/blob/main/data-deletion.md).

## 9. Your Privacy Rights

Depending on your jurisdiction (including under GDPR), you may request access, correction, export, restriction, objection, or deletion of your personal data by emailing [privacy@oudy.works](mailto:privacy@oudy.works).

## 10. Cookies & Browser Storage

For details on cookies, browser storage, reCAPTCHA v3, and analytics technologies used on `reqas.io` and `app.reqas.io`, see the [Reqas Cookie Notice](https://reqas.io/cookies/).

## 11. Changes to This Policy

We may update this Privacy Policy periodically. The latest version will always be published here with an updated "Last Updated" date.
