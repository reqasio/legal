---
title: Privacy Policy
slug: privacy
product: Reqas
company: OudyWorks OÜ
lastUpdated: "2026-12-26"
description: How Reqas (operated by OudyWorks OÜ) collects, processes, and protects personal data across connected messaging and commerce channels.
---

# Reqas Privacy Policy

**Last Updated:** December 26, 2026

**Reqas** ([https://reqas.io](https://reqas.io), [https://app.reqas.io](https://app.reqas.io)) is a unified customer communication and commerce support platform owned and operated by **OudyWorks OÜ** ("**OudyWorks**", "**we**", "**us**", or "**our**").

This Privacy Policy supplements the [OudyWorks OÜ Privacy Policy](https://github.com/OudyWorks/legal/blob/main/privacy-policy.md) with details specific to Reqas and its third-party platform integrations.

## 1. Data Controller & Operator

**OudyWorks OÜ**
Lasnamäe linnaosa, Sepapaja tn 6
Tallinn, Harju 15551, Estonia
Privacy Contact: [privacy@oudy.works](mailto:privacy@oudy.works)
General Inquiries: [business@oudy.works](mailto:business@oudy.works)

## 2. Information Reqas Processes

### 2.1 Account & Workspace Information
When you register or request early access to Reqas, we collect your name, email address, authentication metadata (including social login identifiers if used), workspace name, team member roles, and preferences.

### 2.2 Connected Channel & Commerce Data
When a workspace administrator connects third-party platforms to Reqas, we process data authorized via OAuth or API credentials, including:

- **Messaging & Social Platforms:** Facebook, Instagram, WhatsApp, Threads, TikTok, LinkedIn, Google Business, Telegram, Zalo, Twitter / X, SMS, and Phone.
- **Commerce & Marketplaces:** Shopify, WooCommerce, PrestaShop, Magento, Tokopedia (TikTok Shop), Lazada, Shopee, BigCommerce, AliExpress, YouCan, Lightfunnels, and Storeep.

This data may include messages, public comments, mentions, reviews, attachments, customer profile identifiers (names, handles, avatars, phone numbers), order summaries, draft orders, and support tickets.

### 2.3 OAuth Tokens & Credentials
Access tokens, refresh tokens, and API keys required to sync connected channels are stored securely using encrypted cloud secrets management (Google Cloud Secret Manager) and are never exposed in client-side code.

### 2.4 Shortlinks & Analytics (`l.reqas.io`)
When workspace link tracking is enabled, outbound URLs rewritten via `l.reqas.io` record click counts and basic request metadata to report engagement inside your workspace.

### 2.5 Technical & Log Data
We automatically collect standard diagnostic logs, IP addresses, browser/device information, webhook delivery logs, and security events to maintain reliability and prevent abuse.

## 3. Role Under Data Protection Law

- For **workspace accounts, billing, support inquiries, and website visitors**, OudyWorks OÜ acts as the **Data Controller**.
- For **end-customer messages, comments, reviews, and orders** ingested from channels connected by a business customer, that business customer acts as the **Data Controller** and OudyWorks OÜ acts as the **Data Processor** processing data solely on the customer's behalf to deliver Reqas.

## 4. How We Use Information

We use the information processed through Reqas to:

1. Synchronize inbound messages, comments, mentions, reviews, and orders into a unified multi-tenant inbox.
2. Send replies, reactions, comment moderation actions, and support ticket updates on your behalf.
3. Provide optional workflow automations and AI-assisted reply features configured by your workspace.
4. Authenticate users, enforce tenant isolation and access controls, and secure our APIs.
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

## 6. Sub-Processors & Infrastructure

Reqas relies on trusted cloud infrastructure providers (including Google Cloud / Firebase for hosting, database, authentication, cloud functions, tasks, storage, and secrets management) subject to strict security and confidentiality commitments.

## 7. Data Retention & Deletion

We retain workspace and connected channel data only while your account remains active or as needed to provide the Services. When you disconnect a channel or request deletion, associated tokens and data are revoked and removed in accordance with our [Data Deletion Instructions](/data-deletion/) and the [OudyWorks Data Deletion Policy](https://github.com/OudyWorks/legal/blob/main/data-deletion.md).

## 8. Your Privacy Rights

Depending on your jurisdiction (including under GDPR), you may request access, correction, export, restriction, objection, or deletion of your personal data by emailing [privacy@oudy.works](mailto:privacy@oudy.works).

## 9. Cookies

For details on cookies used on `reqas.io` and `app.reqas.io`, see the [Reqas Cookie Notice](/cookies/).

## 10. Changes to This Policy

We may update this Privacy Policy periodically. The latest version will always be published here with an updated "Last Updated" date.
