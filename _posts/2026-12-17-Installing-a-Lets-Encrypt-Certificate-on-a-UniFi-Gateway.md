---
title: Installing a Lets Encrypt Certificate on a Unifi Gateway
date: 2026-12-17
draft: false
categories: [Homelab, Unifi]
tags: [homelab, unif]     # TAG names should always be lowercase
image: 
   path: ../assets/img/posts/2026/2026-12-17-Installing-a-Lets-Encrypt-Certificate-on-a-UniFi-Gateway/unifi-logo.webp
---

Starting with UniFi OS 5.1, UniFi Cloud Gateways (including the UCG-Ultra) include a native Let's Encrypt ACME client in the web interface with built-in support for Cloudflare DNS-01 challenges. This allows you to issue and auto-renew valid TLS certificates for local access without exposing your gateway to the public internet or using SSH scripts.

---

## Prerequisites

- Firmware Version: UniFi OS 5.1 or newer installed on your Cloud Gateway Ultra.
- Domain: A domain managed by Cloudflare DNS (e.g., `stopfaffing.co.uk`).
- A working knowledge of networking and Linux.
- The ability to change your home networks DHCP and DNS settings.

---

## Create a Scoped Cloudflare API Token

1. Go to [https://dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)
2. Click on your domain (if you have more than one)
3. Click "Get API Token"
4. Click on "Create Custom Token"
![Custom API Token](../assets/img/posts/2026/2026-12-17-Installing-a-Lets-Encrypt-Certificate-on-a-UniFi-Gateway/Custom_Token.webp)

5. Set permissions
   - Zone:Zone:Read
   - Zone:DNS:Edit

![Use API Token](../assets/img/posts/2026/2026-12-17-Installing-a-Lets-Encrypt-Certificate-on-a-UniFi-Gateway/Use_API_Token.webp)

![Valid API token for Unifi](../assets/img/posts/2026/2026-12-17-Installing-a-Lets-Encrypt-Certificate-on-a-UniFi-Gateway/Valid_API_Token.webp)

__Take a Note__ of the _Cloudflare API Token_ as you will need it later when setting up the Unifi Gateway.

---

## Configure Local DNS on the Cloud Gateway Ultra

Because your gateway is accessed locally, create an internal DNS record pointing your chosen hostname to the UCG-Ultra's LAN IP. You do __not__ need a public A record in Cloudflare, as DNS-01 validation only uses temporary `_acme-challenge` TXT records.

1. Open your UniFi Network web interface.

2. Navigate to __Settings → Policy Engine → DNS__ (or __Settings → Routing → DNS__ depending on your Network app version)*.

3. Add a new __Host (A)__ record:
   - __Domain Name:__ `gateway.stopfaffing.co.uk` _(or your preferred subdomain)_
   - __IP Address:__ Your UCG-Ultra's LAN IP (e.g., `192.168.1.1`)

4. Save the record.

> __Verification:__ Running `nslookup gateway.stopfaffing.co.uk` from a device on your LAN resolves directly to your UCG-Ultra's local IP address.

---

## Request the Certificate in UniFi OS

1. In your UniFi OS Console, navigate to __Settings → Control Plane → Console → Certificates__.

2. Select the option to set up a __Let's Encrypt__ automated certificate.

3. Fill in the details:
   - __DNS Provider:__ Cloudflare
   - __Domain:__ `gateway.stopfaffing.co.uk`
   - __API Token:__ Paste the Cloudflare API token created in Step 1.

4. Submit the request and wait 1–2 minutes while UniFi OS creates, verifies, and cleans up the temporary `_acme-challenge` TXT record in Cloudflare.

> __Verification:__ UniFi OS displays __Encryption Automation: successfully set up__ alongside an expiration date approximately 90 days in the future.

---

## Activate the Certificate

1. Remaining in __Settings → Control Plane → Console → Certificates__, locate your newly issued Let's Encrypt certificate in the certificate list.

2. Select it and set it as the __Active__ certificate for the console.
![Unifi Console](../assets/img/posts/2026/2026-12-17-Installing-a-Lets-Encrypt-Certificate-on-a-UniFi-Gateway/Unifi-Console.webp)

> __Verification:** Open `https://gateway.stopfaffing.co.uk` in your browser. The connection will load over HTTPS with a valid Let's Encrypt padlock and no browser security warnings.
