
# Society Management App - Project Instructions

## Product
We are building one iOS application for multiple housing societies.

## User Roles
1. Resident
2. Society Committee
3. Society Administrator

## Product Scope
The first release focuses on society maintenance payment tracking.

Online payment gateway integration is out of scope for MVP.
Payments will initially be tracked and recorded manually.

## Technology Direction
- Native iOS application
- Swift
- SwiftUI
- MVVM-C architecture
- Backend technology will be finalised separately.

## Development Rules
- Prefer simple, maintainable architecture.
- Avoid unnecessary abstractions.
- Keep business logic separate from UI.
- Follow SOLID principles where appropriate.
- Write testable code.
- Follow Swift and SwiftUI best practices.
- Explain architectural decisions before implementing them.

## Multi-Tenancy and Security
- One application supports multiple independent societies.
- Society data must remain isolated.
- Users must only access information they are authorised to access.
- Never assume that hiding a screen is sufficient security.

## AI Development Rules
- Read existing project documentation before implementation.
- Do not invent business requirements.
- Identify unclear requirements and record them in OPEN_DECISIONS.md.
- Do not implement features outside the approved MVP.
- Do not modify unrelated files.
- Do not start coding before presenting an implementation plan.