# ADR-006: Verify Stripe Webhook Signatures

## Status

Accepted

## Date

2026-12-27

## Context

PayGuard exposes an HTTP endpoint that receives webhook events from Stripe.

The endpoint is publicly reachable in a production deployment.

An attacker could send a forged HTTP request containing a fabricated payment event.

A valid-looking JSON payload does not establish the identity or authenticity of its sender.

PayGuard must verify that incoming events were signed using the configured Stripe webhook signing secret.

The verification process must also reduce the risk of replay attacks and protect the original request body.

## Decision

PayGuard will verify every incoming Stripe webhook signature before accepting the event for persistence.

The implementation will use Stripe's official Go SDK signature verification functionality.

### 1. Original Request Body

The HTTP handler must read and preserve the original request body.

The signature verifier must receive the original, unmodified bytes.

The application must not parse and re-serialize the JSON before verification.

### 2. Signature Header

The handler must read the `Stripe-Signature` HTTP header.

Requests without a valid signature header must be rejected.

### 3. Timestamp Tolerance

Signature verification must enforce a configurable timestamp tolerance.

The initial default tolerance will follow Stripe's recommended five-minute window.

The verifier must reject signatures outside the configured tolerance.

### 4. Signing Secret

The webhook signing secret must be supplied through runtime configuration.

It must not be committed to the repository.

The application must not expose the signing secret in logs, error responses, or diagnostic endpoints.

### 5. Request Size

The HTTP handler must enforce a maximum request body size before accepting the payload.

Oversized requests must be rejected.

### 6. Verification Order

The ingestion flow must perform signature verification before accepting an event for persistence.

The intended order is:

1. Read the request body within the configured size limit.
2. Read the signature header.
3. Verify the signature and timestamp.
4. Validate the event structure.
5. Persist the event.
6. Acknowledge successful persistence or confirmed duplicate delivery.

## Alternatives Considered

### 1. Custom HMAC Verification

Rejected because custom cryptographic verification increases implementation risk and requires careful handling of signature parsing, timestamp validation, and comparison.

The official Stripe SDK provides maintained verification functionality.

### 2. Trusting Event Payload Fields

Rejected because event IDs and event types can be fabricated by an arbitrary HTTP client.

### 3. Network Address Allowlisting

Not selected as the primary authenticity mechanism because network location alone does not prove that a request is authentic.

## Consequences

### Positive Consequences

- Rejects forged webhook requests.
- Uses Stripe's maintained verification implementation.
- Reduces replay risk through timestamp tolerance.
- Protects the ingestion boundary.
- Separates authenticity verification from business processing.

### Negative Consequences

- Requires secure signing-secret configuration.
- Requires careful handling of original request bytes.
- Requires dependency maintenance.
- Clock differences can affect timestamp verification.
- Valid signature verification does not prevent duplicate delivery.

## Architectural Constraints

1. Every incoming Stripe event must pass signature verification.
2. Verification must use the original request body.
3. The signing secret must come from secure runtime configuration.
4. Timestamp tolerance must be configurable.
5. Request size must be bounded.
6. Invalid signatures must not create inbox records.
7. Signature verification must use a maintained Stripe library.
8. Secrets and sensitive signature material must not appear in logs.

## Implementation Implications

- Use Stripe's official Go SDK.
- Configure the webhook signing secret at runtime.
- Configure the signature timestamp tolerance.
- Preserve the original request body.
- Enforce an HTTP request body size limit.
- Test valid signatures.
- Test invalid signatures.
- Test expired signatures.
- Test missing signature headers.
- Test oversized requests.
- Test that invalid requests do not create database records.

## Related Requirements

- FR-001: Webhook Reception.
- FR-002: Signature Verification.
- FR-003: Timestamp Tolerance.
- FR-005: Request Size Limits.
- NFR-006: Security.
- NFR-007: Secret Management.
- FS-001: Invalid Signature.
- FS-018: Missing Secret.

## Review Conditions

Revisit this decision if PayGuard adds another payment provider or changes its webhook authentication requirements.