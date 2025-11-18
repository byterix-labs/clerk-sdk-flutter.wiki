# Apple Sign In Implementation Plan

## Overview

This document outlines the design and implementation plan for adding native Apple Sign In support to clerk-sdk-flutter.

**Goal:** Add native Apple Sign In support that matches the iOS SDK's `authenticateWithIdToken` pattern while following the Flutter SDK's existing conventions.

**Related Documentation:**
- [Apple Sign In API Reference](Apple-Sign-In-API-Reference) - Detailed API flow documentation based on clerk-ios analysis

## Architecture

### Design Principles

1. **Token Agnostic:** Accept Apple ID token from any source (user's choice of implementation)
2. **Explicit Transfer:** No automatic transfer flow - users call `auth.transfer()` explicitly
3. **Type Safety:** Type-safe provider enum matching iOS SDK pattern
4. **Leverage Existing:** Reuse existing `createSignIn`/`createSignUp` API infrastructure (already supports `token` parameter)
5. **Minimal Changes:** Add minimal new code, leverage what's already there

### Flow Diagram

```
User Code
  ↓ (obtains Apple ID token via sign_in_with_apple or custom impl)
  ↓
IdTokenProvider enum → Strategy mapping
  ↓
auth.idTokenSignIn() / auth.idTokenSignUp()
  ↓
Existing createSignIn() / createSignUp() (with token param)
  ↓
Clerk API: POST /v1/client/sign_ins or /v1/client/sign_ups
  ↓
Check verification status → if transferable, user calls auth.transfer()
```

---

## Core Components

### Component 1: IdTokenProvider Enum

**Location:** `packages/clerk_auth/lib/src/models/enums.dart`

**Purpose:** Type-safe enumeration of supported ID token providers with automatic strategy mapping.

```dart
/// Supported identity providers for ID token authentication
enum IdTokenProvider {
  /// Sign in with Apple
  apple;

  /// Returns the corresponding Clerk strategy for this provider
  Strategy get strategy => switch (this) {
    IdTokenProvider.apple => Strategy.oauthTokenApple,
  };

  /// Parse from strategy string (reverse mapping)
  static IdTokenProvider? fromStrategy(Strategy strategy) {
    return switch (strategy) {
      Strategy.oauthTokenApple => IdTokenProvider.apple,
      _ => null,
    };
  }
}
```

**Key Points:**
- Currently supports only `.apple`
- Easily extensible for future providers (Google, etc.)
- Maps to existing `Strategy.oauthTokenApple` constant
- Provides reverse mapping for completeness

---

### Component 2: Auth Methods

**Location:** `packages/clerk_auth/lib/src/clerk_auth/auth.dart`

**Purpose:** High-level convenience methods for ID token authentication.

#### Method 1: idTokenSignIn

```dart
/// Sign in with an ID token from a provider (e.g., Apple)
///
/// This method attempts to sign in an existing user using an ID token
/// obtained from an identity provider like Apple.
///
/// **Transfer Flow:**
/// If the user doesn't exist, the verification status will be `transferable`.
/// Call [transfer()] to switch to the sign-up flow.
///
/// **Example:**
/// ```dart
/// await clerk.idTokenSignIn(
///   provider: IdTokenProvider.apple,
///   idToken: credential.identityToken!,
/// );
///
/// // Check if transfer needed
/// if (clerk.signIn?.verification?.status.isTransferable == true) {
///   await clerk.transfer();
/// }
/// ```
///
/// **Parameters:**
/// - [provider]: The identity provider (e.g., [IdTokenProvider.apple])
/// - [idToken]: The ID token string obtained from the provider
///
/// **Throws:**
/// [AuthError] if the API request fails. Errors are also sent to [errorStream].
Future<void> idTokenSignIn({
  required IdTokenProvider provider,
  required String idToken,
}) async {
  await _api
    .createSignIn(
      strategy: provider.strategy,
      token: idToken,
    )
    .then(_housekeeping);
  update();
}
```

#### Method 2: idTokenSignUp

```dart
/// Sign up with an ID token from a provider (e.g., Apple)
///
/// This method attempts to sign up a new user using an ID token
/// obtained from an identity provider like Apple.
///
/// **Transfer Flow:**
/// If the user already exists, the verification status will be `transferable`.
/// Call [transfer()] to switch to the sign-in flow.
///
/// **Example:**
/// ```dart
/// await clerk.idTokenSignUp(
///   provider: IdTokenProvider.apple,
///   idToken: credential.identityToken!,
///   firstName: credential.givenName,
///   lastName: credential.familyName,
/// );
///
/// // Check if transfer needed
/// if (clerk.signUp?.verifications.values.any((v) => v.status.isTransferable) == true) {
///   await clerk.transfer();
/// }
/// ```
///
/// **Parameters:**
/// - [provider]: The identity provider (e.g., [IdTokenProvider.apple])
/// - [idToken]: The ID token string obtained from the provider
/// - [firstName]: Optional first name from the provider's credential
/// - [lastName]: Optional last name from the provider's credential
///
/// **Throws:**
/// [AuthError] if the API request fails. Errors are also sent to [errorStream].
Future<void> idTokenSignUp({
  required IdTokenProvider provider,
  required String idToken,
  String? firstName,
  String? lastName,
}) async {
  await _api
    .createSignUp(
      strategy: provider.strategy,
      token: idToken,
      firstName: firstName,
      lastName: lastName,
    )
    .then(_housekeeping);
  update();
}
```

**Key Points:**
- Follow existing SDK naming conventions (`oauthSignIn`, etc.)
- No automatic transfer - explicit user control
- Reuse existing API methods and error handling
- Comprehensive documentation with examples

---

## Usage Examples

### Basic Sign In Flow

```dart
import 'package:sign_in_with_apple/sign_in_with_apple.dart';
import 'package:clerk_auth/clerk_auth.dart';

// 1. Get Apple credential (user's choice of implementation)
final credential = await SignInWithApple.getAppleIDCredential(
  scopes: [
    AppleIDAuthorizationScopes.email,
    AppleIDAuthorizationScopes.fullName,
  ],
);

// 2. Try sign in first
await clerk.idTokenSignIn(
  provider: IdTokenProvider.apple,
  idToken: credential.identityToken!,
);

// 3. Check if transfer needed
if (clerk.signIn?.verification?.status.isTransferable == true) {
  // User doesn't exist, transfer to sign up
  await clerk.transfer();
}

// 4. Check authentication result
if (clerk.isSignedIn) {
  // Success! User is signed in
  print('Welcome ${clerk.user?.firstName}!');
} else if (clerk.signUp != null) {
  // Transferred to sign up, may need additional info
  print('Sign up in progress');
}
```

### Alternative: Sign Up First

```dart
// If you know the user is new
await clerk.idTokenSignUp(
  provider: IdTokenProvider.apple,
  idToken: credential.identityToken!,
  firstName: credential.givenName,
  lastName: credential.familyName,
);

// Check if transfer needed (user already exists)
if (clerk.signUp?.verifications.values.any((v) => v.status.isTransferable) == true) {
  // User exists, transfer to sign in
  await clerk.transfer();
}

if (clerk.isSignedIn) {
  print('Welcome back!');
}
```

### With Error Handling

```dart
// Listen to error stream
clerk.errorStream.listen((error) {
  print('Auth error: ${error.message}');
});

try {
  final credential = await SignInWithApple.getAppleIDCredential(
    scopes: [AppleIDAuthorizationScopes.email],
  );

  await clerk.idTokenSignIn(
    provider: IdTokenProvider.apple,
    idToken: credential.identityToken!,
  );

  if (clerk.signIn?.verification?.status.isTransferable == true) {
    await clerk.transfer();
  }

  if (clerk.isSignedIn) {
    print('Success!');
  }
} catch (e) {
  print('Sign in failed: $e');
}
```

---

## Error Handling

### Error Flow

Errors flow through the existing `auth.errorStream` mechanism. No new error types needed.

**Common Error Scenarios:**

1. **Invalid Token**
   - Clerk API returns error
   - Error appears in `errorStream`
   - Existing `AuthError` with appropriate code

2. **Network Failure**
   - HTTP request fails
   - Error appears in `errorStream`
   - Existing error handling catches it

3. **Transfer Required but Not Called**
   - Not an error - user state remains in SignIn or SignUp
   - User checks verification status and decides next step

### Error Response Example

```dart
clerk.errorStream.listen((AuthError error) {
  switch (error.code) {
    case AuthErrorCode.networkError:
      showMessage('Network error. Please try again.');
      break;
    case AuthErrorCode.invalidToken:
      showMessage('Invalid Apple ID token.');
      break;
    default:
      showMessage('Authentication failed: ${error.message}');
  }
});
```

---

## Testing Strategy

### Test-Driven Development (TDD)

We will follow strict RED-GREEN-REFACTOR cycles for implementation.

### Phase 1: IdTokenProvider Enum Tests

**File:** `packages/clerk_auth/test/id_token_provider_test.dart`

```dart
import 'package:clerk_auth/clerk_auth.dart';
import 'package:test/test.dart';

void main() {
  group('IdTokenProvider', () {
    test('apple returns correct strategy', () {
      expect(
        IdTokenProvider.apple.strategy,
        equals(Strategy.oauthTokenApple),
      );
    });

    test('fromStrategy returns apple for oauthTokenApple', () {
      expect(
        IdTokenProvider.fromStrategy(Strategy.oauthTokenApple),
        equals(IdTokenProvider.apple),
      );
    });

    test('fromStrategy returns null for non-id-token strategies', () {
      expect(
        IdTokenProvider.fromStrategy(Strategy.password),
        isNull,
      );
    });
  });
}
```

**TDD Steps:**
1. **RED:** Write test → Run → Fails (enum doesn't exist)
2. **GREEN:** Implement enum → Run → Passes
3. **REFACTOR:** Clean up if needed

---

### Phase 2: idTokenSignIn Method Tests

**File:** `packages/clerk_auth/test/auth_id_token_test.dart`

```dart
import 'package:clerk_auth/clerk_auth.dart';
import 'package:clerk_auth/src/clerk_api/api.dart';
import 'package:mockito/mockito.dart';
import 'package:test/test.dart';

void main() {
  group('Auth.idTokenSignIn', () {
    late Auth auth;
    late MockApi mockApi;

    setUp(() {
      mockApi = MockApi();
      auth = Auth(config: testConfig);
      auth._api = mockApi; // Inject mock
    });

    test('calls createSignIn with correct strategy and token', () async {
      final idToken = 'mock_apple_id_token';

      when(mockApi.createSignIn(
        strategy: IdTokenProvider.apple.strategy,
        token: idToken,
      )).thenAnswer((_) async => ApiResponse.success());

      await auth.idTokenSignIn(
        provider: IdTokenProvider.apple,
        idToken: idToken,
      );

      verify(mockApi.createSignIn(
        strategy: IdTokenProvider.apple.strategy,
        token: idToken,
      )).called(1);
    });

    test('calls update after successful API call', () async {
      when(mockApi.createSignIn(
        strategy: any,
        token: any,
      )).thenAnswer((_) async => ApiResponse.success());

      final updateCalled = false;
      // Mock update() or verify state change

      await auth.idTokenSignIn(
        provider: IdTokenProvider.apple,
        idToken: 'token',
      );

      // Verify update() was called or client state changed
    });
  });
}
```

**TDD Steps:**
1. **RED:** Write test → Run → Fails (method doesn't exist)
2. **GREEN:** Implement method → Run → Passes
3. **REFACTOR:** Extract patterns if needed

---

### Phase 3: idTokenSignUp Method Tests

```dart
group('Auth.idTokenSignUp', () {
  test('calls createSignUp with strategy, token, and names', () async {
    final idToken = 'mock_apple_id_token';
    final firstName = 'John';
    final lastName = 'Doe';

    when(mockApi.createSignUp(
      strategy: IdTokenProvider.apple.strategy,
      token: idToken,
      firstName: firstName,
      lastName: lastName,
    )).thenAnswer((_) async => ApiResponse.success());

    await auth.idTokenSignUp(
      provider: IdTokenProvider.apple,
      idToken: idToken,
      firstName: firstName,
      lastName: lastName,
    );

    verify(mockApi.createSignUp(
      strategy: IdTokenProvider.apple.strategy,
      token: idToken,
      firstName: firstName,
      lastName: lastName,
    )).called(1);
  });

  test('works without firstName and lastName', () async {
    when(mockApi.createSignUp(
      strategy: any,
      token: any,
    )).thenAnswer((_) async => ApiResponse.success());

    await auth.idTokenSignUp(
      provider: IdTokenProvider.apple,
      idToken: 'token',
    );

    verify(mockApi.createSignUp(
      strategy: IdTokenProvider.apple.strategy,
      token: 'token',
      firstName: null,
      lastName: null,
    )).called(1);
  });
});
```

**TDD Steps:**
1. **RED:** Write test → Run → Fails
2. **GREEN:** Implement method → Run → Passes
3. **REFACTOR:** DRY up if duplication exists

---

### Phase 4: Integration Tests

**File:** `packages/clerk_auth/test/integration/apple_signin_integration_test.dart`

```dart
group('Apple Sign In Integration', () {
  test('new user flow: signIn → transferable → transfer → signUp', () async {
    // Simulate new user attempting sign in
    await auth.idTokenSignIn(
      provider: IdTokenProvider.apple,
      idToken: mockToken,
    );

    // Should have transferable status
    expect(auth.signIn?.verification?.status.isTransferable, isTrue);

    // Transfer to sign up
    await auth.transfer();

    // Should now have signUp object
    expect(auth.signUp, isNotNull);
  });

  test('existing user flow: signUp → transferable → transfer → signIn', () async {
    // Simulate existing user attempting sign up
    await auth.idTokenSignUp(
      provider: IdTokenProvider.apple,
      idToken: mockToken,
    );

    // Should have transferable status
    expect(
      auth.signUp?.verifications.values.any((v) => v.status.isTransferable),
      isTrue,
    );

    // Transfer to sign in
    await auth.transfer();

    // Should be signed in
    expect(auth.isSignedIn, isTrue);
  });

  test('direct success: signIn → complete (no transfer)', () async {
    // Mock API to return complete status
    await auth.idTokenSignIn(
      provider: IdTokenProvider.apple,
      idToken: mockToken,
    );

    // Should be signed in immediately
    expect(auth.isSignedIn, isTrue);
    expect(auth.signIn?.status, equals(Status.complete));
  });
});
```

---

### Manual Testing Checklist

- [ ] Test with actual Apple Sign In on iOS simulator
- [ ] Test with actual Apple Sign In on iOS device
- [ ] Test with actual Apple Sign In on Android (if platform supports it)
- [ ] Verify new user transfer flow (SignIn → SignUp)
- [ ] Verify existing user transfer flow (SignUp → SignIn)
- [ ] Verify direct success without transfer
- [ ] Verify session creation after successful auth
- [ ] Verify error handling for invalid tokens
- [ ] Verify error handling for network failures
- [ ] Test with and without firstName/lastName

---

## Implementation Plan (TDD Order)

### Step 1: Setup

- [ ] Create feature branch: `git checkout -b feature/apple-sign-in`
- [ ] Review wiki documentation to understand API flow

### Step 2: IdTokenProvider Enum (RED-GREEN-REFACTOR)

- [ ] **RED:** Write `id_token_provider_test.dart` tests
- [ ] **RED:** Run tests → Should fail
- [ ] **GREEN:** Add `IdTokenProvider` enum to `enums.dart`
- [ ] **GREEN:** Implement `strategy` getter
- [ ] **GREEN:** Implement `fromStrategy()` method
- [ ] **GREEN:** Run tests → Should pass
- [ ] **REFACTOR:** Clean up if needed
- [ ] Export enum from main library file

### Step 3: idTokenSignIn Method (RED-GREEN-REFACTOR)

- [ ] **RED:** Write `auth_id_token_test.dart` for `idTokenSignIn`
- [ ] **RED:** Mock API dependencies
- [ ] **RED:** Run tests → Should fail
- [ ] **GREEN:** Implement `idTokenSignIn()` in `auth.dart`
- [ ] **GREEN:** Add documentation comments
- [ ] **GREEN:** Run tests → Should pass
- [ ] **REFACTOR:** Extract common patterns if needed

### Step 4: idTokenSignUp Method (RED-GREEN-REFACTOR)

- [ ] **RED:** Add tests for `idTokenSignUp` to `auth_id_token_test.dart`
- [ ] **RED:** Run tests → Should fail
- [ ] **GREEN:** Implement `idTokenSignUp()` in `auth.dart`
- [ ] **GREEN:** Add documentation comments
- [ ] **GREEN:** Run tests → Should pass
- [ ] **REFACTOR:** DRY up any duplication

### Step 5: Integration Tests

- [ ] **RED:** Write integration tests for transfer flows
- [ ] **GREEN:** Should already pass (using existing `transfer()`)
- [ ] **REFACTOR:** Improve test clarity if needed

### Step 6: Documentation

- [ ] Add Apple Sign In example to package README
- [ ] Document transfer flow pattern
- [ ] Add code examples to method documentation
- [ ] Update CHANGELOG

### Step 7: Manual Testing

- [ ] Test on iOS with real Apple Sign In
- [ ] Test transfer flows manually
- [ ] Verify error handling
- [ ] Test edge cases

### Step 8: Code Review & Merge

- [ ] Create pull request
- [ ] Address review feedback
- [ ] Merge to main

---

## Files to Modify

### New Files

- `packages/clerk_auth/test/id_token_provider_test.dart` - Enum tests
- `packages/clerk_auth/test/auth_id_token_test.dart` - Method tests
- `packages/clerk_auth/test/integration/apple_signin_integration_test.dart` - Integration tests

### Modified Files

- `packages/clerk_auth/lib/src/models/enums.dart`
  - Add `IdTokenProvider` enum

- `packages/clerk_auth/lib/src/clerk_auth/auth.dart`
  - Add `idTokenSignIn()` method
  - Add `idTokenSignUp()` method

- `packages/clerk_auth/lib/clerk_auth.dart`
  - Export `IdTokenProvider`

- `packages/clerk_auth/README.md`
  - Add Apple Sign In usage example

- `packages/clerk_auth/CHANGELOG.md`
  - Document new feature

---

## Future Extensibility

This design easily extends to other ID token providers with minimal changes:

### Adding Google One Tap

```dart
enum IdTokenProvider {
  apple,
  google,  // Add new case
}

// Update strategy getter
Strategy get strategy => switch (this) {
  IdTokenProvider.apple => Strategy.oauthTokenApple,
  IdTokenProvider.google => Strategy.oauthTokenGoogle,  // Add mapping
};

// Update fromStrategy
static IdTokenProvider? fromStrategy(Strategy strategy) {
  return switch (strategy) {
    Strategy.oauthTokenApple => IdTokenProvider.apple,
    Strategy.oauthTokenGoogle => IdTokenProvider.google,  // Add reverse mapping
    _ => null,
  };
}
```

### Usage Stays Consistent

```dart
// Apple
await clerk.idTokenSignIn(
  provider: IdTokenProvider.apple,
  idToken: appleToken,
);

// Google
await clerk.idTokenSignIn(
  provider: IdTokenProvider.google,
  idToken: googleToken,
);
```

---

## Dependencies

### No New Package Dependencies

The clerk_auth package requires **no new dependencies**. Users choose their own Apple Sign In implementation.

### Recommended User Dependencies

Users implementing Apple Sign In should use:

- **iOS/macOS:** `sign_in_with_apple` package
  ```yaml
  dependencies:
    sign_in_with_apple: ^5.0.0
  ```

- **Android:** Same package supports Android with additional setup
  ```yaml
  # Same package works for both platforms
  dependencies:
    sign_in_with_apple: ^5.0.0
  ```

### Alternative: Custom Implementation

Users can also implement their own Apple Sign In flow using platform channels and native code, as long as they provide the ID token to clerk_auth.

---

## Summary

### What We're Adding

1. **IdTokenProvider enum** - Type-safe provider enumeration
2. **auth.idTokenSignIn()** - High-level sign in method
3. **auth.idTokenSignUp()** - High-level sign up method
4. **Comprehensive tests** - Unit and integration tests
5. **Documentation** - Usage examples and API docs

### What We're NOT Changing

- No changes to existing API methods
- No changes to transfer flow logic
- No new dependencies
- No changes to error handling

### Benefits

- **Simple API:** Two clear methods matching iOS SDK pattern
- **Flexible:** Works with any Apple Sign In implementation
- **Type-safe:** Enum prevents string errors
- **Testable:** Full test coverage following TDD
- **Extensible:** Easy to add more ID token providers
- **Consistent:** Follows existing SDK patterns and conventions

---

## References

- [Apple Sign In API Reference](Apple-Sign-In-API-Reference) - Complete API flow documentation
- [clerk-ios Source](https://github.com/clerk/clerk-ios) - iOS SDK reference implementation
- [Clerk API Docs](https://clerk.com/docs/reference/backend-api) - Official API documentation
- [sign_in_with_apple Package](https://pub.dev/packages/sign_in_with_apple) - Recommended Flutter package
