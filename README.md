# Meta OAuth WhatsApp Onboarding Flow

**Author:** VINOD YOGI | Senior Team Lead
**Version:** 1.0
**Date:** 2026-02-10
**Service:** WhatsApp Client Service

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Two Onboarding Paths](#3-two-onboarding-paths)
4. [Complete Flow: Step-by-Step](#4-complete-flow-step-by-step)
5. [Encrypted Link Generation & Email Delivery](#5-encrypted-link-generation--email-delivery)
6. [Landing Page Flow](#6-landing-page-flow)
7. [Meta Embedded Signup Steps](#7-meta-embedded-signup-steps)
8. [Callback Processing](#8-callback-processing)
9. [Payment Method Requirement (Broadnet vs BAB)](#9-payment-method-requirement-broadnet-vs-bab)
10. [Error Handling & Edge Cases](#10-error-handling--edge-cases)
11. [AES Encryption Specification](#11-aes-encryption-specification)
12. [API Contract](#12-api-contract)
13. [Security Considerations](#13-security-considerations)
14. [Database Schema](#14-database-schema)
15. [Frontend UI States](#15-frontend-ui-states)

---

## 1. Overview

This document describes the end-to-end Meta OAuth onboarding flow for WhatsApp Business API integration. The system supports two partner paths:

| Partner    | App ID               | Callback Endpoint   | Payment Required         |
|------------|----------------------|---------------------|--------------------------|
| **BAB**    | `BAB_APP_ID`         | `POST /callback`    | No (credit-based)        |
| **Broadnet** | `APP_ID` (Broadnet) | `POST /direct/callback` | Yes (add payment method) |

**Key Principle:** All link generation and callback payloads are AES-encrypted using `PBKDF2WithHmacSHA256 + AES/CBC/PKCS5Padding` to prevent tampering and unauthorized access.

---

## 2. Architecture Diagram

```
                          ONBOARDING FLOW OVERVIEW
 ============================================================================

 [Admin Panel]                                                  [Meta Platform]
      |                                                               |
      |  1. Generate encrypted onboarding link                        |
      |     (AES/CBC + PBKDF2)                                       |
      v                                                               |
 [Link Generation API]                                                |
      |                                                               |
      |  2. Store link + expiry in DB (link_expiry table)             |
      |                                                               |
      |  3. Send email with encrypted link                            |
      v                                                               |
 [Email Service] -----> [Client Email Inbox]                          |
                              |                                       |
                              |  4. Client clicks link                |
                              v                                       |
                       [Landing Page]                                 |
                              |                                       |
                              |  5. Decrypt & validate link           |
                              |     - Check expiry                    |
                              |     - Validate signature              |
                              v                                       |
                       [Onboarding UI]                                |
                              |                                       |
                              |  6. Show partner info                 |
                              |     (BAB or Broadnet)                 |
                              |                                       |
                              |  7. "Connect with Meta" button        |
                              |                                       |
                              +-------------------------------------->|
                              |                                       |
                              |  8. Meta Embedded Signup Dialog       |
                              |     - Login to Facebook               |
                              |     - Select/Create Business          |
                              |     - Create WABA                     |
                              |     - Add Phone Number                |
                              |     - (Broadnet: Add Payment Method)  |
                              |                                       |
                              |<--------------------------------------+
                              |  9. Receive: code, waba_id,           |
                              |     phone_number_id, business_id      |
                              v                                       |
                       [Frontend Callback Handler]                    |
                              |                                       |
                              |  10. Encrypt payload (AES)            |
                              |      Call backend API                 |
                              v                                       |
                 +------ [API Gateway] ------+                        |
                 |                           |                        |
          [BAB_APP_ID?]            [BROADNET_APP_ID?]                 |
                 |                           |                        |
                 v                           v                        |
          POST /callback          POST /direct/callback               |
                 |                           |                        |
                 v                           v                        |
       [processBabOnboarding]    [processMetaOnboarding]              |
                 |                           |                        |
                 |  - Generate ESB token     |  - Facebook OAuth      |
                 |  - Fetch phone details    |  - Register phone      |
                 |  - Save to DB             |  - Subscribe webhook   |
                 |  - Update global maps     |  - Fetch phone details |
                 |                           |  - Save to DB          |
                 |                           |  - Update global maps  |
                 v                           v                        |
          [SUCCESS / ERROR Response]  [SUCCESS / ERROR Response]      |
                 |                           |                        |
                 v                           v                        |
          [Frontend: Show congratulations or error popup]             |
```

---

## 3. Two Onboarding Paths

### Path A: BAB (Business API Bridge)

```
Flow:  Email Link -> Landing Page -> Meta Signup -> POST /callback
Token: ESB token generated via TokenESBabApi
Credit: Works on credit system - NO payment method needed
App ID: GlobalVarsWhatsapp.BAB_APP_ID
```

### Path B: Broadnet (Direct Meta OAuth)

```
Flow:  Email Link -> Landing Page -> Meta Signup -> POST /direct/callback
Token: Facebook OAuth token via FacebookOAuthApi
Credit: REQUIRES payment method in Meta Business Manager
        (Template messages will fail without payment method)
App ID: GlobalVarsWhatsapp.APP_ID
```

---

## 4. Complete Flow: Step-by-Step

### Step 1: Admin Initiates Onboarding

```
Admin Panel -> "Invite Client for WhatsApp Onboarding"
                  |
                  |- Select partner type: BAB or Broadnet
                  |- Enter client email
                  |- Enter client username (system_id)
                  |- Set link expiry duration (default: 24 hours)
                  |
                  v
           [Generate Onboarding Link API]
```

### Step 2: Generate Encrypted Link

```
Payload to encrypt:
{
    "username": "client_system_id",
    "partnerType": "BAB" | "BROADNET",
    "appId": "<BAB_APP_ID or APP_ID>",
    "timestamp": 1707580800000,
    "expiresAt": "2026-02-11T12:00:00"
}

Encrypted using: EncryptionAlgorithms.encryptData(jsonPayload, PASSPHRASE)
Output format:   saltHex(32) + ivHex(32) + base64(ciphertext)

Final Link:
https://<domain>/onboarding?token=<encrypted_payload>&ref=<username>
```

### Step 3: Store Link in Database

```sql
INSERT INTO link_expiry (system_id, link_url, expiry_time)
VALUES ('client_system_id', '<encrypted_link>', '2026-02-11 12:00:00');
```

### Step 4: Send Email to Client

```
Email contains:
  - Subject: "WhatsApp Business API Onboarding Invitation"
  - Body:
      - Company branding
      - Instructions for onboarding
      - Encrypted link (button/hyperlink)
      - Link expiry notice
      - Support contact info
```

### Step 5: Client Opens Landing Page

```
Client clicks email link -> Landing Page loads
                              |
                              |- Decrypt token from URL
                              |- Validate link expiry
                              |- Determine partner type (BAB/Broadnet)
                              |- Display appropriate onboarding UI
```

### Step 6: Meta Embedded Signup

```
Client clicks "Connect with Meta" button
    |
    |- Opens Meta Embedded Signup dialog
    |- Client completes Facebook login
    |- Client selects/creates Business Portfolio
    |- Client creates/selects WABA
    |- Client adds/verifies phone number
    |- [Broadnet only] Client adds payment method
    |
    v
Meta returns: { code, waba_id, phone_number_id, business_id }
```

### Step 7: Backend Callback

```
Frontend encrypts callback data -> Calls backend API
    |
    |- BAB partner    -> POST /callback
    |- Broadnet partner -> POST /direct/callback
    |
    v
Backend processes and returns result
```

### Step 8: Show Result to Client

```
SUCCESS -> Congratulations popup
ERROR   -> Error popup with message
EXPIRED -> Link expired popup
```

---

## 5. Encrypted Link Generation & Email Delivery

### Link Generation API

```
POST /api/onboarding/generate-link

Request Headers:
  username: admin_user
  ipAddress: 192.168.1.10

Request Body:
{
    "clientUsername": "new_client",
    "clientEmail": "client@company.com",
    "partnerType": "BAB",          // "BAB" or "BROADNET"
    "expiryHours": 24              // Link validity in hours
}
```

### Encryption Process

```java
// 1. Build the payload JSON
String payload = objectMapper.writeValueAsString(Map.of(
    "username",    clientUsername,
    "partnerType", partnerType,
    "appId",       partnerType.equals("BAB") ? BAB_APP_ID : APP_ID,
    "timestamp",   System.currentTimeMillis(),
    "expiresAt",   expiryTime.toString()
));

// 2. Encrypt using AES/CBC/PKCS5Padding with PBKDF2 key derivation
String encryptedToken = EncryptionAlgorithms.encryptData(payload, PASSPHRASE);
// Output: saltHex(32 chars) + ivHex(32 chars) + base64(ciphertext)

// 3. URL-safe encode the token
String urlSafeToken = URLEncoder.encode(encryptedToken, StandardCharsets.UTF_8);

// 4. Build the onboarding link
String link = BASE_URL + "/onboarding?token=" + urlSafeToken + "&ref=" + clientUsername;
```

### Email Delivery

```java
// 5. Store link + expiry in DB
LinkExpiry linkExpiry = new LinkExpiry(clientUsername, link, expiryTime);
linkExpiryRepository.save(linkExpiry);

// 6. Send email via SMTP
EmailSender.sendSSLMessage(
    new String[]{ clientEmail },
    "WhatsApp Business API - Onboarding Invitation",
    buildOnboardingEmailBody(clientUsername, link, partnerType, expiryTime),
    "noreply@yourdomain.com"
);
```

### Decryption Process (On Landing Page / Backend)

```java
// 1. URL-decode the token
String encryptedToken = URLDecoder.decode(tokenParam, StandardCharsets.UTF_8);

// 2. Decrypt using AES
String decryptedJson = EncryptionAlgorithms.decryptData(encryptedToken, PASSPHRASE);
// Internally:
//   - Extracts salt (first 32 chars hex)
//   - Extracts IV (next 32 chars hex)
//   - Extracts ciphertext (remaining base64)
//   - Derives key via PBKDF2WithHmacSHA256 (1000 iterations, 256-bit)
//   - Decrypts with AES/CBC/PKCS5Padding

// 3. Parse and validate
OnboardingPayload payload = objectMapper.readValue(decryptedJson, OnboardingPayload.class);

// 4. Check expiry
if (LocalDateTime.now().isAfter(payload.getExpiresAt())) {
    throw new LinkExpiredException("This onboarding link has expired.");
}
```

---

## 6. Landing Page Flow

### URL Structure

```
https://<domain>/onboarding?token=<AES_encrypted_payload>&ref=<username>
```

### Landing Page State Machine

```
              [URL Received]
                   |
                   v
           [Decrypt Token]
                   |
          +--------+--------+
          |                 |
    [Decryption OK]   [Decryption FAIL]
          |                 |
          v                 v
    [Check Expiry]    [ERROR PAGE]
          |           "Invalid or tampered link"
     +----+----+
     |         |
  [Valid]   [Expired]
     |         |
     v         v
  [ONBOARDING  [EXPIRED PAGE]
   PAGE]       "This link has expired.
     |          Please request a new one."
     |
     v
  [Show Welcome Text]
  "Welcome to WhatsApp Business
   API Onboarding"
     |
     v
  [Show Partner Info]
  +-----------+-----------+
  |                       |
  [BAB Info]         [Broadnet Info]
  "Powered by BAB"   "Powered by Broadnet"
  "Credit-based"     "IMPORTANT: You will need
  "No payment         to add a payment method
   method needed"     in Meta Business Manager
                      for template messages"
     |                       |
     +----------+------------+
                |
                v
  [Show Onboarding Steps]
  Step 1: Login to Facebook
  Step 2: Select/Create Business
  Step 3: Create WABA
  Step 4: Add Phone Number
  Step 5: [Broadnet] Add Payment Method
     |
     v
  ["Connect with Meta" Button]
```

---

## 7. Meta Embedded Signup Steps

### Facebook Embedded Signup SDK Integration

```javascript
// Initialize Facebook SDK with appropriate App ID
FB.init({
    appId: decryptedPayload.appId,  // BAB_APP_ID or APP_ID
    autoLogAppEvents: true,
    xfbml: true,
    version: 'v21.0'
});

// Launch Embedded Signup
FB.login(function(response) {
    if (response.authResponse) {
        // SUCCESS: Extract auth code
        const code = response.authResponse.code;

        // Get additional data from signup extras
        const wabaId = response.authResponse.waba_id;
        const phoneNumberId = response.authResponse.phone_number_id;
        const businessId = response.authResponse.business_id;

        // Proceed to callback
        handleOnboardingCallback(code, wabaId, phoneNumberId, businessId);
    } else {
        // User cancelled or error
        showErrorPopup("Meta signup was cancelled or failed.");
    }
}, {
    config_id: '<CONFIG_ID>',
    response_type: 'code',
    override_default_response_type: true,
    extras: {
        setup: {
            // Pre-fill if available
        }
    }
});
```

### Meta Signup Steps (User Performs)

```
+----------------------------------------------------------+
|                META EMBEDDED SIGNUP DIALOG                 |
+----------------------------------------------------------+
|                                                           |
|  STEP 1: Facebook Login                                   |
|  +-------------------------------------------------+     |
|  | Enter Facebook email and password                |     |
|  | Or "Continue with Google"                        |     |
|  +-------------------------------------------------+     |
|                        |                                  |
|                        v                                  |
|  STEP 2: Select Business Portfolio                        |
|  +-------------------------------------------------+     |
|  | [ ] Use existing business: "My Company Inc"      |     |
|  | [ ] Create new business portfolio                |     |
|  +-------------------------------------------------+     |
|                        |                                  |
|                        v                                  |
|  STEP 3: Create/Select WhatsApp Business Account          |
|  +-------------------------------------------------+     |
|  | Account Name: [________________]                 |     |
|  | Timezone:     [UTC+05:30 India ]                 |     |
|  | Currency:     [INR             ]                 |     |
|  +-------------------------------------------------+     |
|                        |                                  |
|                        v                                  |
|  STEP 4: Add & Verify Phone Number                        |
|  +-------------------------------------------------+     |
|  | Phone: [+91] [_____________]                     |     |
|  | Display Name: [________________]                 |     |
|  | Category: [Business Services   ]                 |     |
|  |                                                  |     |
|  | Verification: OTP sent to phone                  |     |
|  | Enter OTP: [______]                              |     |
|  +-------------------------------------------------+     |
|                        |                                  |
|                        v                                  |
|  STEP 5: [BROADNET ONLY] Add Payment Method               |
|  +-------------------------------------------------+     |
|  | NOTE: Required for sending template messages     |     |
|  |                                                  |     |
|  | Payment options:                                 |     |
|  |   - Credit/Debit Card                            |     |
|  |   - PayPal                                       |     |
|  |   - Online Banking (UPI for India)               |     |
|  |                                                  |     |
|  | If skipped: Template messages will FAIL           |     |
|  +-------------------------------------------------+     |
|                        |                                  |
|                        v                                  |
|  STEP 6: Review & Confirm                                 |
|  +-------------------------------------------------+     |
|  | Business: My Company Inc                         |     |
|  | WABA: 123456789012345                            |     |
|  | Phone: +91 6263815568                            |     |
|  | [  Complete Setup  ]                             |     |
|  +-------------------------------------------------+     |
|                                                           |
+----------------------------------------------------------+
```

---

## 8. Callback Processing

### Frontend -> Backend Encrypted Request

```javascript
async function handleOnboardingCallback(code, wabaId, phoneNumberId, businessId) {
    // 1. Build payload
    const payload = JSON.stringify({
        code: code,
        wabaId: wabaId,
        phoneNumberId: phoneNumberId,
        businessId: businessId
    });

    // 2. Encrypt payload using AES (same algorithm as backend)
    const encryptedPayload = aesEncrypt(payload, PASSPHRASE);

    // 3. Determine endpoint based on partner type
    const endpoint = partnerType === 'BAB' ? '/callback' : '/direct/callback';

    // 4. Call backend
    try {
        const response = await fetch(API_BASE + endpoint, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'username': encryptedUsername,   // AES encrypted
                'ipAddress': clientIpAddress
            },
            body: encryptedPayload   // AES encrypted body
        });

        if (response.ok) {
            showCongratulationsPopup();
        } else {
            const error = await response.json();
            showErrorPopup(error.message);
        }
    } catch (err) {
        showErrorPopup("Network error. Please try again.");
    }
}
```

### Backend Decryption & Processing

```java
// In a request filter or controller interceptor:

// 1. Decrypt the request body
String decryptedBody = EncryptionAlgorithms.decryptData(encryptedBody, PASSPHRASE);
TokenEsbRequest tokenRequest = objectMapper.readValue(decryptedBody, TokenEsbRequest.class);

// 2. Decrypt the username header
String decryptedUsername = EncryptionAlgorithms.decryptData(encryptedUsername, PASSPHRASE);
```

### BAB Callback Flow (`POST /callback`)

```
[Encrypted Request Received]
         |
         v
[Decrypt Request Body & Headers]
         |
         v
[TokenESBabApi.generateToken()]
  - Sends: code, wabaId, phoneNumberId
  - Returns: ESB access token
         |
    +----+----+
    |         |
 [Success] [Failure]
    |         |
    |         v
    |    throw InternalServerException
    |    "Failed to generate ESB token."
    v
[WhatsappBusinessManagementApi.retrievePhoneNumber()]
  - Fetches phone details from Meta
         |
    +----+----+
    |         |
 [Found]  [Not Found]
    |         |
    |         v
    |    throw NotFoundException
    |    "Phone number not found on Meta."
    v
[Save OnboardedBusinessClient to DB]
  - username, wabaId, phoneNumberId
  - accessToken (ESB token)
  - partnerAppId = BAB_APP_ID
  - displayPhoneNumber, verifiedName, qualityRating
  - status = "ACTIVE"
         |
         v
[Update Global Maps]
  - WABA_ID_MAPPING[wabaId] = username
  - ONBOARDED_BUSINESS[username] = client
         |
         v
[Return 200: "Your onboarding process has been completed."]
```

### Broadnet Callback Flow (`POST /direct/callback`)

```
[Encrypted Request Received]
         |
         v
[Decrypt Request Body & Headers]
         |
         v
[FacebookOAuthApi.generateToken()]
  - Sends: APP_ID, SECRET, code
  - Returns: Facebook OAuth access token
         |
    +----+----+
    |         |
 [Success] [Failure]
    |         |
    |         v
    |    throw InternalServerException
    |    "Meta OAuth failed to generate access token."
    v
[FacebookOAuthApi.register(phoneNumberId)]
  - Registers the phone with WhatsApp Cloud API
         |
    +----+----+
    |         |
 [Success] [Failure]
    |         |
    |         v
    |    throw InternalServerException
    |    "Meta phone registration failed."
    v
[WhatsappBusinessManagementApi.retrievePhoneNumber()]
  - Fetches phone details from Meta
         |
    +----+----+
    |         |
 [Found]  [Not Found]
    |         |
    |         v
    |    throw NotFoundException
    |    "Meta phone number not found."
    v
[FacebookOAuthApi.subscribeApp(wabaId)]
  - Subscribes WABA to webhook
  - Sets: WEBHOOK_URL, WEBHOOK_TOKEN
         |
         v
[FacebookOAuthApi.getSubscribedApps(wabaId)]
  - Verifies webhook subscription
  - Logs callback URL and API data
         |
         v
[Save OnboardedBusinessClient to DB]
  - username, wabaId, phoneNumberId
  - accessToken (OAuth token)
  - partnerAppId = APP_ID (Broadnet)
  - displayPhoneNumber, verifiedName, qualityRating
  - status = "ACTIVE"
         |
         v
[Update Global Maps]
  - WABA_ID_MAPPING[wabaId] = username
  - ONBOARDED_BUSINESS[username] = client
         |
         v
[Return 200: "Meta onboarding completed successfully."]
```

---

## 9. Payment Method Requirement (Broadnet vs BAB)

### Critical Difference

```
+================================================================+
|                    PAYMENT METHOD MATRIX                        |
+================================================================+
|                                                                 |
|  PARTNER: BAB (Business API Bridge)                             |
|  +---------------------------------------------------------+   |
|  | Payment Method: NOT REQUIRED                             |   |
|  | Billing Model:  Credit-based via BAB ESB                 |   |
|  | Template Msgs:  WORK without payment method              |   |
|  | How it works:   BAB manages billing centrally.           |   |
|  |                 Costs are deducted from pre-loaded        |   |
|  |                 credit balance managed by BAB.            |   |
|  +---------------------------------------------------------+   |
|                                                                 |
|  PARTNER: BROADNET (Direct Meta OAuth)                          |
|  +---------------------------------------------------------+   |
|  | Payment Method: REQUIRED                                 |   |
|  | Billing Model:  Direct Meta billing (pay-as-you-go)      |   |
|  | Template Msgs:  FAIL without payment method              |   |
|  | Warning:        Client MUST add a valid payment method   |   |
|  |                 in Meta Business Manager before sending   |   |
|  |                 template messages.                        |   |
|  |                                                          |   |
|  | What happens without payment:                            |   |
|  |   - Onboarding completes successfully                    |   |
|  |   - Webhook receives messages                            |   |
|  |   - Session messages work (within 24hr window)           |   |
|  |   - Template messages FAIL with error:                   |   |
|  |     "Payment method required for template messages"      |   |
|  +---------------------------------------------------------+   |
|                                                                 |
+================================================================+
```

### Broadnet Payment Warning (Landing Page)

The landing page MUST display the following warning for Broadnet onboarding:

```
+--------------------------------------------------------------+
|  WARNING - Payment Method Required                     |
|                                                              |
|  You are onboarding via Broadnet (Direct Meta).              |
|                                                              |
|  To send template messages, you MUST add a payment           |
|  method in your Meta Business Manager after completing       |
|  the onboarding process.                                     |
|                                                              |
|  Without a payment method:                                   |
|   - You CAN receive messages                                 |
|   - You CAN reply within the 24-hour window                  |
|   - You CANNOT send template messages                        |
|   - You CANNOT initiate conversations                        |
|                                                              |
|  How to add payment:                                         |
|  1. Go to Meta Business Manager                              |
|  2. Navigate to Payment Settings                             |
|  3. Add Credit Card, PayPal, or UPI                          |
|                                                              |
|  [I Understand, Continue to Onboarding]                      |
+--------------------------------------------------------------+
```

---

## 10. Error Handling & Edge Cases

### Error States & Popup Messages

```
+================================================================+
|                     ERROR HANDLING MATRIX                        |
+================================================================+

STATE: LINK_EXPIRED
+----------------------------------------------------------+
| Trigger: LocalDateTime.now() > payload.expiresAt         |
| OR:      link_expiry.expiry_time has passed              |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |         Link Expired                                 | |
| |                                                      | |
| |  This onboarding link has expired.                   | |
| |                                                      | |
| |  Please contact your administrator to                | |
| |  request a new onboarding invitation.                | |
| |                                                      | |
| |           [Contact Support]                          | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: LINK_INVALID / TAMPERED
+----------------------------------------------------------+
| Trigger: AES decryption fails                            |
| OR:      JSON parse fails after decryption               |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |         Invalid Link                                 | |
| |                                                      | |
| |  This onboarding link is invalid or has been         | |
| |  tampered with.                                      | |
| |                                                      | |
| |  Please use the original link from your email        | |
| |  or request a new one from your administrator.       | |
| |                                                      | |
| |           [Contact Support]                          | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: META_SIGNUP_CANCELLED
+----------------------------------------------------------+
| Trigger: User closes Meta Embedded Signup dialog         |
| OR:      FB.login returns no authResponse                |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |         Setup Cancelled                              | |
| |                                                      | |
| |  The Meta Business signup was cancelled.             | |
| |  You can try again by clicking the                   | |
| |  "Connect with Meta" button.                         | |
| |                                                      | |
| |        [Try Again]    [Cancel]                       | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: META_SIGNUP_ERROR
+----------------------------------------------------------+
| Trigger: Meta returns error during Embedded Signup       |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |         Meta Signup Error                            | |
| |                                                      | |
| |  An error occurred during the Meta Business          | |
| |  signup process.                                     | |
| |                                                      | |
| |  Error: <error_description from Meta>                | |
| |                                                      | |
| |  Please try again. If the problem persists,          | |
| |  contact support.                                    | |
| |                                                      | |
| |        [Try Again]    [Contact Support]              | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: TOKEN_GENERATION_FAILED
+----------------------------------------------------------+
| Trigger: BAB - ESB token generation fails                |
|          Broadnet - OAuth token generation fails          |
| HTTP:    500 Internal Server Error                       |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |         Token Generation Failed                      | |
| |                                                      | |
| |  We could not generate an access token for your      | |
| |  WhatsApp Business Account.                          | |
| |                                                      | |
| |  This may be a temporary issue. Please try again.    | |
| |                                                      | |
| |  If the issue persists, the authorization code       | |
| |  may have expired. Request a new onboarding link.    | |
| |                                                      | |
| |        [Try Again]    [Contact Support]              | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: PHONE_NOT_FOUND
+----------------------------------------------------------+
| Trigger: Meta API returns null for phone number          |
| HTTP:    404 Not Found                                   |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |         Phone Number Not Found                       | |
| |                                                      | |
| |  The phone number registered during signup           | |
| |  could not be found on Meta's platform.              | |
| |                                                      | |
| |  This may happen if:                                 | |
| |   - The phone number was not properly registered     | |
| |   - There was a sync delay with Meta                 | |
| |                                                      | |
| |  Please try the onboarding process again.            | |
| |                                                      | |
| |        [Try Again]    [Contact Support]              | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: PHONE_REGISTRATION_FAILED (Broadnet only)
+----------------------------------------------------------+
| Trigger: FacebookOAuthApi.register() returns false       |
| HTTP:    500 Internal Server Error                       |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |         Phone Registration Failed                    | |
| |                                                      | |
| |  Your phone number could not be registered           | |
| |  with the WhatsApp Cloud API.                        | |
| |                                                      | |
| |  Possible reasons:                                   | |
| |   - Phone already registered with another app        | |
| |   - Invalid phone number                             | |
| |   - Meta API temporarily unavailable                 | |
| |                                                      | |
| |        [Try Again]    [Contact Support]              | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: WEBHOOK_SUBSCRIPTION_FAILED (Broadnet only)
+----------------------------------------------------------+
| Trigger: subscribeApp() returns success=false            |
| Note:    This is logged as WARNING, not blocking         |
|          Onboarding still completes                      |
|                                                          |
| UI:      Show warning banner (not blocking popup)        |
| +------------------------------------------------------+ |
| |  Webhook subscription may not be fully configured.   | |
| |  You might not receive incoming messages immediately. | |
| |  Contact support if messages are not delivered.      | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+

STATE: SUCCESS
+----------------------------------------------------------+
| Trigger: Backend returns 200 OK                          |
|                                                          |
| POPUP:                                                   |
| +------------------------------------------------------+ |
| |       Congratulations!                               | |
| |                                                      | |
| |  Your WhatsApp Business Account has been             | |
| |  successfully onboarded!                             | |
| |                                                      | |
| |  Account Details:                                    | |
| |   Business Name: <verified_name>                     | |
| |   Phone: <display_phone_number>                      | |
| |   WABA ID: <waba_id>                                 | |
| |   Status: ACTIVE                                     | |
| |                                                      | |
| |  [BAB]: You're all set! Start sending messages.      | |
| |  [Broadnet]: Remember to add a payment method        | |
| |              in Meta Business Manager to send         | |
| |              template messages.                       | |
| |                                                      | |
| |           [Go to Dashboard]                          | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+
```

---

## 11. AES Encryption Specification

### Algorithm Details

```
+================================================================+
|                  AES ENCRYPTION SPECIFICATION                   |
+================================================================+

Algorithm:      AES/CBC/PKCS5Padding
Key Derivation: PBKDF2WithHmacSHA256
Key Size:       256 bits
Salt Size:      16 bytes (random, SecureRandom)
IV Size:        16 bytes (random, SecureRandom)
PBKDF2 Iterations: 1000
Padding:        PKCS5

Output Format:  saltHex(32 chars) + ivHex(32 chars) + base64(ciphertext)
                |--- 32 chars ---|--- 32 chars ---|--- variable ---|

Class:          com.hti.util.EncryptionAlgorithms
```

### Encryption Flow

```
                    ENCRYPTION

  [Plaintext JSON]
        |
        v
  [Generate Random Salt] (16 bytes via SecureRandom)
        |
        v
  [Generate Random IV] (16 bytes via SecureRandom)
        |
        v
  [PBKDF2 Key Derivation]
    Input:  passphrase + salt
    Algo:   PBKDF2WithHmacSHA256
    Iters:  1000
    Output: 256-bit AES key
        |
        v
  [AES/CBC Encrypt]
    Input:  plaintext bytes + AES key + IV
    Algo:   AES/CBC/PKCS5Padding
    Output: ciphertext bytes
        |
        v
  [Encode Output]
    saltHex  = Hex.encodeHexString(salt)      // 32 chars
    ivHex    = Hex.encodeHexString(iv)         // 32 chars
    cipher64 = Base64.encode(ciphertext)       // variable
        |
        v
  [Final Output] = saltHex + ivHex + cipher64


                    DECRYPTION

  [Encrypted String]
        |
        v
  [Extract Components]
    salt     = input[0..31]                    // 32 hex chars
    iv       = input[32..63]                   // 32 hex chars
    cipher64 = input[64..]                     // remaining base64
        |
        v
  [Decode Components]
    saltBytes  = Hex.decodeHex(salt)
    ivBytes    = Hex.decodeHex(iv)
    cipherBytes = Base64.decode(cipher64)
        |
        v
  [PBKDF2 Key Derivation]
    Input:  passphrase + saltBytes
    Algo:   PBKDF2WithHmacSHA256
    Iters:  1000
    Output: 256-bit AES key
        |
        v
  [AES/CBC Decrypt]
    Input:  cipherBytes + AES key + ivBytes
    Algo:   AES/CBC/PKCS5Padding
    Output: plaintext bytes
        |
        v
  [Plaintext JSON]
```

### Encryption Points in the Flow

```
POINT 1: Link Generation (Backend -> Email)
  Encrypt: { username, partnerType, appId, timestamp, expiresAt }
  Purpose: Prevent link tampering and unauthorized access

POINT 2: Callback Request (Frontend -> Backend)
  Encrypt: { code, wabaId, phoneNumberId, businessId }
  Purpose: Protect OAuth code and IDs in transit

POINT 3: Username Header (Frontend -> Backend)
  Encrypt: username string
  Purpose: Prevent header spoofing

All encryption uses the SAME passphrase (shared secret between
frontend and backend, stored in environment variables).
```

---

## 12. API Contract

### API 1: Generate Onboarding Link

```
POST /api/onboarding/generate-link

Request Headers:
  Content-Type: application/json
  username: <admin_username>
  ipAddress: <admin_ip>

Request Body:
{
    "clientUsername": "new_client",
    "clientEmail": "client@company.com",
    "partnerType": "BAB",             // "BAB" or "BROADNET"
    "expiryHours": 24                 // default 24
}

Success Response (200):
{
    "status": "success",
    "message": "Onboarding link generated and sent to client@company.com",
    "data": {
        "linkId": 12345,
        "expiresAt": "2026-02-11T12:00:00",
        "clientUsername": "new_client"
    }
}

Error Responses:
  400: { "status": "error", "message": "Invalid partner type" }
  400: { "status": "error", "message": "Invalid email address" }
  500: { "status": "error", "message": "Failed to send email" }
```

### API 2: BAB Onboarding Callback

```
POST /callback

Request Headers:
  Content-Type: application/json
  username: <AES_encrypted_username>
  ipAddress: <client_ip>

Request Body (AES Encrypted):
  Encrypted string containing:
  {
      "code": "AQAHcsj...xyz",
      "wabaId": "123456789012345",
      "phoneNumberId": "9876543210",
      "businessId": "9876522243210"
  }

Success Response (200):
  "Your onboarding process has been completed."

Error Responses:
  400: Bad Request - Invalid or malformed request
  401: Unauthorized - Missing headers
  404: { "message": "Phone number not found on Meta." }
  500: { "message": "Failed to generate ESB token." }
  500: { "message": "Failed to fetch Meta phone number: <details>" }
```

### API 3: Broadnet (Direct Meta) Onboarding Callback

```
POST /direct/callback

Request Headers:
  Content-Type: application/json
  username: <AES_encrypted_username>
  ipAddress: <client_ip>

Request Body (AES Encrypted):
  Encrypted string containing:
  {
      "code": "AQBxyz...abc",
      "wabaId": "123456789012345",
      "phoneNumberId": "9876543210",
      "businessId": "9876522243210"
  }

Success Response (200):
  "Meta onboarding completed successfully."

Error Responses:
  400: Bad Request
  401: Unauthorized
  404: { "message": "Meta phone number not found." }
  500: { "message": "Meta OAuth failed to generate access token." }
  500: { "message": "Meta phone registration failed." }
  500: { "message": "Phone retrieval failed: <details>" }
```

### API 4: Validate Onboarding Link (Landing Page)

```
POST /api/onboarding/validate-link

Request Body:
{
    "token": "<AES_encrypted_token_from_URL>",
    "ref": "<username>"
}

Success Response (200):
{
    "status": "valid",
    "partnerType": "BAB",
    "appId": "123456789",
    "username": "new_client",
    "expiresAt": "2026-02-11T12:00:00"
}

Error Responses:
  400: { "status": "invalid", "message": "Invalid or tampered link" }
  410: { "status": "expired", "message": "This onboarding link has expired" }
```

---

## 13. Security Considerations

### Encryption Security

```
1. AES Key Management
   - Passphrase stored in environment variables (never hardcoded)
   - Different passphrases for different environments (dev/staging/prod)
   - Passphrase rotation policy: every 90 days

2. Link Security
   - Each link has unique random salt + IV (prevents rainbow table attacks)
   - Links are time-bound (default 24-hour expiry)
   - Links are single-use (mark as used after successful onboarding)
   - URL tokens are URL-encoded to prevent injection

3. Request Security
   - All callback requests are AES encrypted
   - Username header is encrypted (prevents spoofing)
   - IP address is logged for audit trail
   - HTTPS enforced for all endpoints

4. OAuth Security
   - Authorization codes are short-lived (Meta standard: 10 minutes)
   - Codes are single-use (Meta enforces this)
   - App Secret is never exposed to frontend
   - Token exchange happens server-side only

5. Token Storage
   - Access tokens stored as LONGTEXT in DB (supports long tokens)
   - Token generation timestamp tracked
   - Tokens are NOT exposed in API responses

6. Rate Limiting (Recommended)
   - Link generation: Max 5 per client per hour
   - Callback endpoint: Max 3 attempts per link
   - Failed attempts: Lock after 5 consecutive failures
```

### PBKDF2 Security Note

```
Current:  1000 iterations
Note:     OWASP recommends 600,000+ iterations for PBKDF2-SHA256.
          Consider increasing iterations for production use.
          Alternatively, consider Argon2id for key derivation.
```

---

## 14. Database Schema

### link_expiry Table

```sql
CREATE TABLE link_expiry (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    system_id   VARCHAR(255) NOT NULL,
    link_url    TEXT         NOT NULL,
    expiry_time DATETIME     NOT NULL,

    -- Recommended additions:
    partner_type  VARCHAR(20)  DEFAULT 'BAB',
    is_used       BOOLEAN      DEFAULT FALSE,
    used_at       DATETIME     NULL,
    created_at    DATETIME     DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_system_id (system_id),
    INDEX idx_expiry_time (expiry_time)
);
```

### onboarded_business_client Table

```sql
CREATE TABLE onboarded_business_client (
    app_id                BINARY(16)   PRIMARY KEY,  -- UUID
    app_name              VARCHAR(255) NOT NULL,
    username              VARCHAR(255),
    business_id           VARCHAR(255),
    partner_app_id        VARCHAR(255),              -- BAB_APP_ID or APP_ID
    waba_id               VARCHAR(255),
    access_token          LONGTEXT,
    token_generated_at    DATETIME,
    phone_number_id       VARCHAR(255),
    display_phone_number  VARCHAR(50),
    verified_name         VARCHAR(255),
    quality_rating        VARCHAR(20),
    webhook_url           VARCHAR(500),
    last_onboarded_time   BIGINT,
    status                VARCHAR(20)  DEFAULT 'ACTIVE',
    disable_info          TEXT,
    ban_info              TEXT,
    restriction_info      TEXT,
    current_limit         VARCHAR(20)  DEFAULT '250',
    verification_reason   TEXT,
    verification_rejection TEXT,
    description           VARCHAR(500),
    is_sandbox            BOOLEAN      DEFAULT TRUE,
    created_at            DATETIME,
    updated_at            DATETIME,

    INDEX idx_username (username),
    INDEX idx_waba_id (waba_id),
    INDEX idx_status (status)
);
```

---

## 15. Frontend UI States

### State Machine

```
                    [INITIAL]
                       |
                       v
              [LOADING / DECRYPTING]
                       |
            +----------+----------+
            |          |          |
         [VALID]   [EXPIRED]  [INVALID]
            |          |          |
            v          v          v
       [WELCOME]  [EXPIRED   [ERROR
            |      PAGE]      PAGE]
            v
       [PARTNER INFO]
       (BAB or Broadnet
        + payment warning)
            |
            v
       [ONBOARDING STEPS]
            |
            v
       [CONNECT WITH META]
            |
      +-----+-----+
      |            |
   [META OK]  [META CANCEL/ERROR]
      |            |
      v            v
   [PROCESSING] [ERROR POPUP]
   (calling API)   |
      |            v
   +--+--+     [RETRY or EXIT]
   |     |
[OK]  [FAIL]
   |     |
   v     v
[CONGRATS  [ERROR POPUP]
 POPUP]       |
   |          v
   v       [RETRY or
[DASHBOARD] CONTACT SUPPORT]
```

### UI Component Summary

| State | Component | Description |
|-------|-----------|-------------|
| LOADING | Spinner + "Validating your link..." | Decryption in progress |
| EXPIRED | Expired icon + message + support link | Link has expired |
| INVALID | Error icon + message + support link | Decryption failed / tampered |
| WELCOME | Brand header + welcome text | Partner logo + description |
| PARTNER_INFO | Info cards | BAB: credit info / Broadnet: payment warning |
| STEPS | Step cards (1-5) | Visual guide of Meta signup steps |
| CONNECT | "Connect with Meta" CTA button | Launches FB Embedded Signup |
| PROCESSING | Full-screen loader | API call in progress |
| SUCCESS | Confetti + congratulations card | Account details + next steps |
| ERROR | Error card + retry button | Error message + support link |

---

## Sequence Diagram (Text)

```
Admin          System         Email         Client        LandingPage     Meta          Backend
  |               |              |             |               |            |               |
  |--generate---->|              |             |               |            |               |
  |  link req     |              |             |               |            |               |
  |               |--encrypt---->|             |               |            |               |
  |               |  payload     |             |               |            |               |
  |               |--store link->|             |               |            |               |
  |               |  in DB       |             |               |            |               |
  |               |              |--send email-|               |            |               |
  |               |              |  with link  |               |            |               |
  |               |              |             |               |            |               |
  |               |              |             |--click link-->|            |               |
  |               |              |             |               |            |               |
  |               |              |             |               |--decrypt-->|               |
  |               |              |             |               |  token     |               |
  |               |              |             |               |            |               |
  |               |              |             |               |--validate->|               |
  |               |              |             |               |  expiry    |               |
  |               |              |             |               |            |               |
  |               |              |             |  <--show UI---|            |               |
  |               |              |             |  (welcome +   |            |               |
  |               |              |             |   steps +     |            |               |
  |               |              |             |   partner     |            |               |
  |               |              |             |   info)       |            |               |
  |               |              |             |               |            |               |
  |               |              |             |--click--------|----------->|               |
  |               |              |             |  "Connect     |            |               |
  |               |              |             |   with Meta"  |            |               |
  |               |              |             |               |            |               |
  |               |              |             |<---embedded---|------------|               |
  |               |              |             |    signup     |            |               |
  |               |              |             |    dialog     |            |               |
  |               |              |             |               |            |               |
  |               |              |             |---complete----|----------->|               |
  |               |              |             |   signup      |            |               |
  |               |              |             |               |            |               |
  |               |              |             |<--code,waba---|------------|               |
  |               |              |             |  phone,biz_id |            |               |
  |               |              |             |               |            |               |
  |               |              |             |--encrypt------|------------|--callback---->|
  |               |              |             |  payload      |            | /callback or  |
  |               |              |             |               |            | /direct/      |
  |               |              |             |               |            | callback      |
  |               |              |             |               |            |               |
  |               |              |             |               |            |  decrypt &    |
  |               |              |             |               |            |  process      |
  |               |              |             |               |            |               |
  |               |              |             |               |            |  generate     |
  |               |              |             |               |            |  token        |
  |               |              |             |               |            |               |
  |               |              |             |               |            |  fetch phone  |
  |               |              |             |               |            |  details      |
  |               |              |             |               |            |               |
  |               |              |             |               |            |  [Broadnet]   |
  |               |              |             |               |            |  register     |
  |               |              |             |               |            |  phone        |
  |               |              |             |               |            |               |
  |               |              |             |               |            |  [Broadnet]   |
  |               |              |             |               |            |  subscribe    |
  |               |              |             |               |            |  webhook      |
  |               |              |             |               |            |               |
  |               |              |             |               |            |  save to DB   |
  |               |              |             |               |            |               |
  |               |              |             |<--200 OK------|------------|<--response----|
  |               |              |             |               |            |               |
  |               |              |             |  show         |            |               |
  |               |              |             |  congrats     |            |               |
  |               |              |             |  popup        |            |               |
  |               |              |             |               |            |               |
```

---

## Appendix A: Environment Variables

```properties
# Meta Configuration
WHATSAPP_APP_ID=<Broadnet_App_ID>
WHATSAPP_BAB_APP_ID=<BAB_App_ID>
WHATSAPP_APP_SECRET=<App_Secret>
WHATSAPP_BAB_SYSTEM_TOKEN=<BAB_System_Token>
WHATSAPP_SYSTEM_TOKEN=<System_Token>
WHATSAPP_WEBHOOK_URL=<Webhook_Callback_URL>
WHATSAPP_WEBHOOK_VERIFY_TOKEN=<Webhook_Verify_Token>

# Encryption
AES_PASSPHRASE=<shared_secret_for_AES>

# Email
SMTP_HOST=<smtp_server>
SMTP_PORT=<smtp_port>
SMTP_USER=<smtp_user>
SMTP_PASSWORD=<smtp_password>

# Application
ONBOARDING_BASE_URL=https://<domain>
ONBOARDING_LINK_EXPIRY_HOURS=24
```

## Appendix B: Checklist for Go-Live

```
[ ] AES passphrase set in environment variables (all services)
[ ] Meta App IDs configured (BAB + Broadnet)
[ ] Email SMTP server configured and tested
[ ] Landing page deployed with correct BASE_URL
[ ] SSL/TLS certificates valid for all domains
[ ] CORS configured for landing page -> backend communication
[ ] Rate limiting enabled on callback endpoints
[ ] link_expiry table created with indexes
[ ] onboarded_business_client table migrated
[ ] Webhook URL accessible from Meta servers
[ ] Facebook SDK config_id set for Embedded Signup
[ ] Frontend AES library compatible with backend (same passphrase, same algo)
[ ] Error logging and monitoring configured (Sentry DSN)
[ ] Payment method warning displayed for Broadnet clients
[ ] Link single-use enforcement implemented
[ ] PBKDF2 iterations reviewed for production security
```

---

*End of Document*
