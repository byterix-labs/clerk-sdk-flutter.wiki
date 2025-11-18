# Apple Sign In API Reference

This document details the Clerk API request flows for implementing native Apple Sign In, based on analysis of the [clerk-ios SDK](https://github.com/clerk/clerk-ios).

## Table of Contents

- [Overview](#overview)
- [API Endpoints](#api-endpoints)
- [Sign In Flow](#sign-in-flow)
- [Sign Up Flow](#sign-up-flow)
- [Transfer Flow](#transfer-flow)
- [Response Structures](#response-structures)
- [Status Values](#status-values)
- [Complete Flow Examples](#complete-flow-examples)
- [Implementation Guide for Flutter](#implementation-guide-for-flutter)

---

## Overview

Apple Sign In with Clerk uses an **ID Token-based authentication strategy** with automatic transfer flow detection. The SDK:

1. Obtains an Apple ID token via `AuthenticationServices` framework
2. Sends the token to Clerk API using strategy `"oauth_token_apple"`
3. Handles automatic transfer between SignIn ↔ SignUp based on user existence
4. Creates a session upon successful authentication

**Key Insight:** Clerk uses a two-phase approach where you attempt one flow (SignIn or SignUp), and the API tells you if you need to switch to the other flow based on whether the user already exists.

---

## API Endpoints

### Sign In
- **Endpoint:** `POST /v1/client/sign_ins`
- **Purpose:** Authenticate existing users with Apple ID token

### Sign Up
- **Endpoint:** `POST /v1/client/sign_ups`
- **Purpose:** Register new users with Apple ID token

### Transfer
- **Endpoint:** Same endpoints with `transfer: true` parameter
- **Purpose:** Switch between SignIn ↔ SignUp when user existence doesn't match initial attempt

---

## Sign In Flow

### Request

**Endpoint:** `POST /v1/client/sign_ins`

**Headers:**
```
Content-Type: application/x-www-form-urlencoded
```

**Body Parameters (URL-encoded):**
```
strategy: "oauth_token_apple"
token: "<apple_id_token>"
locale: "en-US"  // Device locale (BCP-47 format)
```

**Code Reference:** [SignInService.swift:29-39](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/SignIn/SignInService.swift#L29-L39)

### Response

```json
{
  "response": {
    "id": "signin_2a1b3c4d5e6f7g8h",
    "status": "complete",
    "identifier": "user@example.com",
    "supported_identifiers": ["email_address", "phone_number"],
    "supported_first_factors": [...],
    "supported_second_factors": null,
    "first_factor_verification": {
      "status": "verified",
      "strategy": "oauth_token_apple",
      "attempts": 0,
      "expire_at": "2025-01-19T10:30:00.000Z",
      "error": null,
      "external_verification_redirect_url": null,
      "nonce": null
    },
    "second_factor_verification": null,
    "user_data": {
      "first_name": "John",
      "last_name": "Doe",
      "email_address": "user@example.com",
      "has_image": true,
      "image_url": "https://..."
    },
    "created_session_id": "sess_1a2b3c4d5e6f7g8h"
  },
  "client": {
    "id": "client_xxx",
    "sessions": [...],
    "sign_in": {...},
    "sign_up": null,
    "last_active_session_id": "sess_1a2b3c4d5e6f7g8h"
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `response.id` | String | Unique identifier for this sign-in attempt |
| `response.status` | String | Current status (see [Status Values](#status-values)) |
| `response.identifier` | String | User's authentication identifier (email/phone/username) |
| `response.first_factor_verification` | Object | State of first factor verification |
| `response.created_session_id` | String | Session ID when status is `"complete"` |
| `client` | Object | Full client object with sessions |

---

## Sign Up Flow

### Request

**Endpoint:** `POST /v1/client/sign_ups`

**Headers:**
```
Content-Type: application/x-www-form-urlencoded
```

**Body Parameters (URL-encoded):**
```
strategy: "oauth_token_apple"
token: "<apple_id_token>"
first_name: "John"      // Optional, extracted from Apple credential
last_name: "Doe"        // Optional, extracted from Apple credential
locale: "en-US"         // Device locale (BCP-47 format)
legal_accepted: true    // Optional, GDPR/legal compliance flag
```

**Code Reference:** [SignUpService.swift:23-35](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/SignUp/SignUpService.swift#L23-L35)

### Response

```json
{
  "response": {
    "id": "signup_2a1b3c4d5e6f7g8h",
    "status": "complete",
    "email_address": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "username": null,
    "phone_number": null,
    "web3_wallet": null,
    "password_enabled": false,
    "verifications": {
      "email_address": {
        "status": "verified",
        "strategy": "from_oauth_apple",
        "attempts": null,
        "expire_at": null
      },
      "external_account": {
        "status": "verified",
        "strategy": "oauth_token_apple",
        "external_verification_redirect_url": null,
        "error": null,
        "expire_at": "2025-01-19T10:30:00.000Z"
      }
    },
    "unsafe_metadata": {},
    "created_session_id": "sess_1a2b3c4d5e6f7g8h",
    "created_user_id": "user_2a1b3c4d5e6f7g8h",
    "abandon_at": "2025-01-20T09:30:00.000Z"
  },
  "client": {
    "id": "client_xxx",
    "sessions": [...],
    "sign_in": null,
    "sign_up": {...},
    "last_active_session_id": "sess_1a2b3c4d5e6f7g8h"
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `response.id` | String | Unique identifier for this sign-up attempt |
| `response.status` | String | Current status (see [Status Values](#status-values)) |
| `response.email_address` | String | User's email from Apple |
| `response.first_name` | String | User's first name (if provided) |
| `response.last_name` | String | User's last name (if provided) |
| `response.verifications` | Object | Verification states for various fields |
| `response.created_session_id` | String | Session ID when status is `"complete"` |
| `response.created_user_id` | String | New user ID when status is `"complete"` |

---

## Transfer Flow

The transfer flow handles cases where:
- User tries to **sign in** but doesn't exist → Transfer to **sign up**
- User tries to **sign up** but already exists → Transfer to **sign in**

### Detecting Transfer Need

**For SignIn:**
```javascript
if (response.first_factor_verification.status === "transferable") {
  // User doesn't exist, need to sign up
}
```

**For SignUp:**
```javascript
if (response.verifications.external_account.status === "transferable") {
  // User already exists, need to sign in
}
```

**Code References:**
- SignIn: [SignIn.swift:handleTransferFlow](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/SignIn/SignIn.swift)
- SignUp: [SignUp.swift:handleTransferFlow](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/SignUp/SignUp.swift)

### Transfer Request

**Endpoint:** `POST /v1/client/sign_ups` (if transferring from SignIn)
**OR**
**Endpoint:** `POST /v1/client/sign_ins` (if transferring from SignUp)

**Body Parameters:**
```
transfer: true
locale: "en-US"
```

The transfer request retrieves user information from the active SignIn/SignUp attempt to complete the opposite flow.

---

## Response Structures

### Verification Object

```json
{
  "status": "verified" | "transferable" | "unverified" | "failed" | "expired",
  "strategy": "oauth_token_apple",
  "attempts": 0,
  "expire_at": "2025-01-19T10:30:00.000Z",
  "error": null,
  "external_verification_redirect_url": null,
  "nonce": null
}
```

**Code Reference:** [Verification.swift](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/Verification.swift)

### Client Object

The `client` object in responses contains:
- All active sessions
- Current sign_in attempt (if any)
- Current sign_up attempt (if any)
- Last active session ID
- Environment configuration

---

## Status Values

### Verification Status
**Code Reference:** [Verification.swift:57-65](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/Verification.swift#L57-L65)

| Status | Description |
|--------|-------------|
| `verified` | User successfully authenticated |
| `transferable` | User exists/doesn't exist, need to switch flow |
| `unverified` | Verification not complete |
| `failed` | Verification failed |
| `expired` | Verification expired |

### SignIn Status
**Code Reference:** [SignInStatus.swift:14-23](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/SignIn/SignInStatus.swift#L14-L23)

| Status | Description |
|--------|-------------|
| `complete` | User signed in successfully |
| `needs_identifier` | Identifier missing |
| `needs_first_factor` | First factor verification required |
| `needs_second_factor` | 2FA required |
| `needs_new_password` | Password reset required |

### SignUp Status
**Code Reference:** [SignUpStatus.swift:13-17](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/Models/SignUp/SignUpStatus.swift#L13-L17)

| Status | Description |
|--------|-------------|
| `complete` | Sign up finished, user & session created |
| `missing_requirements` | Required fields not provided/verified |
| `abandoned` | Inactive for 24+ hours |

---

## Complete Flow Examples

### Example 1: New User (SignIn → SignUp Transfer)

User doesn't exist in Clerk, attempting to sign in:

```
Step 1: Attempt SignIn
POST /v1/client/sign_ins
Body: {
  strategy: "oauth_token_apple",
  token: "eyJhbGc..."
}

Response: {
  response: {
    id: "signin_xxx",
    status: "needs_first_factor",
    first_factor_verification: {
      status: "transferable"
    }
  }
}

Step 2: Auto-transfer to SignUp
POST /v1/client/sign_ups
Body: {
  transfer: true,
  locale: "en-US"
}

Response: {
  response: {
    id: "signup_xxx",
    status: "complete",
    created_session_id: "sess_xxx",
    created_user_id: "user_xxx"
  }
}
```

### Example 2: Existing User (SignUp → SignIn Transfer)

User already exists, attempting to sign up:

```
Step 1: Attempt SignUp
POST /v1/client/sign_ups
Body: {
  strategy: "oauth_token_apple",
  token: "eyJhbGc...",
  first_name: "John",
  last_name: "Doe"
}

Response: {
  response: {
    id: "signup_xxx",
    status: "missing_requirements",
    verifications: {
      external_account: {
        status: "transferable"
      }
    }
  }
}

Step 2: Auto-transfer to SignIn
POST /v1/client/sign_ins
Body: {
  transfer: true,
  locale: "en-US"
}

Response: {
  response: {
    id: "signin_xxx",
    status: "complete",
    created_session_id: "sess_xxx"
  }
}
```

### Example 3: Direct Success (No Transfer)

User exists and signs in directly:

```
Step 1: Attempt SignIn
POST /v1/client/sign_ins
Body: {
  strategy: "oauth_token_apple",
  token: "eyJhbGc..."
}

Response: {
  response: {
    id: "signin_xxx",
    status: "complete",
    created_session_id: "sess_xxx",
    first_factor_verification: {
      status: "verified"
    }
  }
}

// No transfer needed, session created immediately
```

### Example 4: Multi-Factor Authentication Required

User has 2FA enabled:

```
Step 1: Attempt SignIn
POST /v1/client/sign_ins
Body: {
  strategy: "oauth_token_apple",
  token: "eyJhbGc..."
}

Response: {
  response: {
    id: "signin_xxx",
    status: "needs_second_factor",
    first_factor_verification: {
      status: "verified"
    },
    supported_second_factors: [
      { strategy: "phone_code", phone_number: "+1***5678" },
      { strategy: "totp" }
    ]
  }
}

Step 2: Prepare Second Factor (example: phone_code)
POST /v1/client/sign_ins/signin_xxx/prepare_second_factor
Body: {
  strategy: "phone_code"
}

Step 3: Attempt Second Factor
POST /v1/client/sign_ins/signin_xxx/attempt_second_factor
Body: {
  strategy: "phone_code",
  code: "123456"
}

Response: {
  response: {
    id: "signin_xxx",
    status: "complete",
    created_session_id: "sess_xxx"
  }
}
```

---

## Implementation Guide for Flutter

### High-Level Flow

**Code Reference:** [SignInWithAppleUtils.swift](https://github.com/clerk/clerk-ios/blob/main/Sources/Clerk/ClerkUI/Utils/SignInWithAppleUtils.swift)

The iOS SDK provides a smart utility that automatically handles both flows:

```swift
// iOS SDK Implementation
func signIn() async throws -> TransferFlowResult {
    let credential = try await SignInWithAppleHelper.getAppleIdCredential()
    let idToken = credential.tokenString

    if Clerk.shared.environment.signUpIsPublic {
        // Try SignUp first with name extraction
        return try await SignUp.authenticateWithIdToken(
            provider: .apple,
            idToken: idToken,
            firstName: credential.fullName?.givenName,
            lastName: credential.fullName?.familyName
        )
    } else {
        // Try SignIn first
        return try await SignIn.authenticateWithIdToken(
            provider: .apple,
            idToken: idToken
        )
    }
}
```

### Flutter Implementation Steps

1. **Obtain Apple ID Token**
   ```dart
   import 'package:sign_in_with_apple/sign_in_with_apple.dart';

   final credential = await SignInWithApple.getAppleIDCredential(
     scopes: [
       AppleIDAuthorizationScopes.email,
       AppleIDAuthorizationScopes.fullName,
     ],
   );

   final idToken = credential.identityToken;
   final firstName = credential.givenName;
   final lastName = credential.familyName;
   ```

2. **Decide Initial Flow**
   ```dart
   // Based on your app configuration
   final useSignUpFlow = environment.signUpIsPublic;
   ```

3. **Make Initial Request**
   ```dart
   final endpoint = useSignUpFlow
     ? '/v1/client/sign_ups'
     : '/v1/client/sign_ins';

   final body = {
     'strategy': 'oauth_token_apple',
     'token': idToken,
     if (useSignUpFlow && firstName != null) 'first_name': firstName,
     if (useSignUpFlow && lastName != null) 'last_name': lastName,
     'locale': Platform.localeName, // e.g., 'en_US'
   };

   final response = await http.post(
     Uri.parse('$baseUrl$endpoint'),
     headers: {'Content-Type': 'application/x-www-form-urlencoded'},
     body: body,
   );
   ```

4. **Check for Transfer Need**
   ```dart
   final data = jsonDecode(response.body);
   final responseData = data['response'];

   bool needsTransfer = false;

   if (useSignUpFlow) {
     // Check if user already exists
     final verification = responseData['verifications']?['external_account'];
     needsTransfer = verification?['status'] == 'transferable';
   } else {
     // Check if user doesn't exist
     final verification = responseData['first_factor_verification'];
     needsTransfer = verification?['status'] == 'transferable';
   }
   ```

5. **Handle Transfer if Needed**
   ```dart
   if (needsTransfer) {
     final transferEndpoint = useSignUpFlow
       ? '/v1/client/sign_ins'  // Switch to SignIn
       : '/v1/client/sign_ups'; // Switch to SignUp

     final transferResponse = await http.post(
       Uri.parse('$baseUrl$transferEndpoint'),
       headers: {'Content-Type': 'application/x-www-form-urlencoded'},
       body: {
         'transfer': 'true',
         'locale': Platform.localeName,
       },
     );

     final transferData = jsonDecode(transferResponse.body);
     responseData = transferData['response'];
   }
   ```

6. **Handle Additional Verification Steps**
   ```dart
   final status = responseData['status'];

   if (status == 'needs_second_factor') {
     // Handle 2FA flow
     final secondFactors = responseData['supported_second_factors'];
     // Present UI for second factor selection and verification
   } else if (status == 'needs_new_password') {
     // Handle password reset flow
   }
   ```

7. **Create Session on Success**
   ```dart
   if (responseData['status'] == 'complete') {
     final sessionId = responseData['created_session_id'];

     // Set as active session
     await clerkClient.setActiveSession(sessionId);

     // Session is now active and user is authenticated
   }
   ```

### Complete Flutter Example

```dart
import 'package:sign_in_with_apple/sign_in_with_apple.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';
import 'dart:io';

class ClerkAppleSignIn {
  final String baseUrl;
  final bool signUpIsPublic;

  ClerkAppleSignIn({
    required this.baseUrl,
    this.signUpIsPublic = true,
  });

  Future<Map<String, dynamic>> authenticateWithApple() async {
    // Step 1: Get Apple credential
    final credential = await SignInWithApple.getAppleIDCredential(
      scopes: [
        AppleIDAuthorizationScopes.email,
        AppleIDAuthorizationScopes.fullName,
      ],
    );

    final idToken = credential.identityToken!;
    final firstName = credential.givenName;
    final lastName = credential.familyName;

    // Step 2: Try initial flow
    var endpoint = signUpIsPublic
      ? '/v1/client/sign_ups'
      : '/v1/client/sign_ins';

    var body = {
      'strategy': 'oauth_token_apple',
      'token': idToken,
      'locale': Platform.localeName.replaceAll('_', '-'), // Convert to BCP-47
    };

    if (signUpIsPublic) {
      if (firstName != null) body['first_name'] = firstName;
      if (lastName != null) body['last_name'] = lastName;
    }

    var response = await _makeRequest(endpoint, body);
    var responseData = response['response'];

    // Step 3: Check for transfer
    final needsTransfer = _checkNeedsTransfer(
      responseData,
      isSignUpFlow: signUpIsPublic,
    );

    if (needsTransfer) {
      endpoint = signUpIsPublic
        ? '/v1/client/sign_ins'
        : '/v1/client/sign_ups';

      response = await _makeRequest(endpoint, {
        'transfer': 'true',
        'locale': Platform.localeName.replaceAll('_', '-'),
      });

      responseData = response['response'];
    }

    // Step 4: Return result
    return responseData;
  }

  Future<Map<String, dynamic>> _makeRequest(
    String endpoint,
    Map<String, String> body,
  ) async {
    final response = await http.post(
      Uri.parse('$baseUrl$endpoint'),
      headers: {'Content-Type': 'application/x-www-form-urlencoded'},
      body: body,
    );

    if (response.statusCode != 200) {
      throw Exception('Clerk API error: ${response.body}');
    }

    return jsonDecode(response.body);
  }

  bool _checkNeedsTransfer(
    Map<String, dynamic> responseData, {
    required bool isSignUpFlow,
  }) {
    if (isSignUpFlow) {
      final verification = responseData['verifications']?['external_account'];
      return verification?['status'] == 'transferable';
    } else {
      final verification = responseData['first_factor_verification'];
      return verification?['status'] == 'transferable';
    }
  }
}
```

### Usage Example

```dart
final clerkApple = ClerkAppleSignIn(
  baseUrl: 'https://api.clerk.dev',
  signUpIsPublic: true,
);

try {
  final result = await clerkApple.authenticateWithApple();

  if (result['status'] == 'complete') {
    final sessionId = result['created_session_id'];
    print('Authentication successful! Session: $sessionId');

    // Set active session in your Clerk client
    await clerk.setActiveSession(sessionId);
  } else if (result['status'] == 'needs_second_factor') {
    // Handle 2FA
    print('Second factor required');
  }
} catch (e) {
  print('Authentication failed: $e');
}
```

---

## Additional Resources

- [clerk-ios Source Code](https://github.com/clerk/clerk-ios)
- [Clerk API Documentation](https://clerk.com/docs/reference/backend-api)
- [Sign in with Apple - Apple Developer](https://developer.apple.com/sign-in-with-apple/)
- [sign_in_with_apple Flutter Package](https://pub.dev/packages/sign_in_with_apple)

---

## Notes

- All API requests use `application/x-www-form-urlencoded` content type
- Locale should be in BCP-47 format (e.g., `en-US`, not `en_US`)
- The `client` object in responses contains full session state
- Apple ID tokens are short-lived; obtain them immediately before sending to Clerk
- The SDK automatically handles nonce generation for Apple Sign In requests
- Transfer flow is automatic in iOS SDK but must be manually implemented in Flutter
