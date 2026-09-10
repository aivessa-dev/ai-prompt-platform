# AI Prompt Discovery, Generation & Inspiration Platform

An Android platform for discovering, searching, generating, and using high-quality AI prompts.

The product is designed around a simple principle:

> The prompt is the first-class content. Images are used primarily as a discovery and preview medium.

---

## Project Status

**Current Stage:** Phase 13 — Implementation

**Current Milestone:** M0 — Foundation

The project is being implemented using a cloud-first and cost-controlled development approach.

---

## Product Vision

The platform combines three core capabilities:

### 1. Discover

Users can discover and explore AI prompts through:

- Trending prompts
- New prompts
- Most Copied prompts
- Categories
- Tags
- Keyword search
- Permanent Prompt ID search

### 2. Generate

Users can describe what they want in natural language and receive a professionally structured AI prompt.

### 3. Use

Users can:

- Copy a prompt
- Open Gemini
- Open ChatGPT
- Favorite a prompt
- Share a prompt
- View similar prompts

---

## MVP Scope

The MVP focuses on AI image prompts.

### Included

- Six interface languages:
  - Persian
  - English
  - Arabic
  - Turkish
  - German
  - Russian
- RTL and LTR support
- Image prompt discovery
- Trending prompts
- New prompts
- Most Copied prompts
- Categories and tags
- Global search
- Permanent numeric Prompt IDs
- Prompt detail pages
- Copy to Android clipboard
- Gemini integration through external app/web launching
- ChatGPT integration through external app/web launching
- Local favorites
- Recently viewed prompts
- Copy history
- Basic prompt generation
- Prompt quality checking
- Content reporting
- Admin content management
- Rights and moderation workflow
- Offline caching for selected content
- Backend-driven content and configuration

### Not Included in MVP

The following features are intentionally excluded from the MVP:

- AI image generation
- AI video generation
- Image-to-prompt
- Voice-to-prompt
- Advanced semantic search
- AI recommendation engine
- Social networking
- Comments and followers
- Creator marketplace
- Subscriptions
- Virtual Influencer / AI Character system
- Video and infographic content types

The architecture remains extensible for these future capabilities.

---

## Core Product Principles

- Prompt-first architecture
- No mandatory user account
- Backend-driven content
- Permanent public Prompt IDs
- Minimal friction for copying and using prompts
- Offline-first caching where practical
- Strong security and privacy
- Rights-aware content management
- Human review for sensitive moderation decisions
- Cost-controlled infrastructure
- Modular and extensible architecture
- Clear separation between UI language and prompt language

---

## Technology Stack

### Android App

- Kotlin
- Jetpack Compose
- Material 3
- MVVM
- Clean Architecture
- Repository Pattern
- Use Cases
- Coroutines
- Flow
- Hilt
- Room
- DataStore
- Coil
- Paging

### Backend

- Supabase
- PostgreSQL
- Supabase Storage
- Supabase Edge Functions
- Row Level Security (RLS)

### AI

- Gemini API
- Server-side AI provider integration
- Structured AI output
- Schema validation
- Safety validation
- Rule-based quality checking

### Admin Panel

- Next.js
- TypeScript
- Supabase authentication and authorization

### Source Control

- GitHub

### Development

- GitHub Codespaces
- GitHub Actions
- Cloud-first development workflow

### Android Testing Device

- Samsung Galaxy A36 5G

---

## Backend Architecture

The backend follows a modular monolith / serverless architecture.

Core backend areas include:

- Prompts
- Search
- Generation
- Reports
- App Configuration
- Administration
- Authentication
- Validation
- Security
- Logging
- Rate Limiting

Business-critical operations are handled through backend services rather than exposing unrestricted database access to the client.

---

## Database Architecture

PostgreSQL is the primary database.

The central entity is the `Prompt`.

Core data entities include:

- Prompt
- PromptVersion
- Media
- Category
- CategoryTranslation
- Tag
- AIModel
- PromptCategory
- PromptTag
- PromptModel
- Rights
- Source
- Creator
- Favorite
- RecentlyViewed
- CopyHistory
- Generation
- Report
- AnalyticsEvent
- AppConfig

The database is designed to support future expansion without requiring a fundamental redesign.

---

## Search Architecture

Search is implemented in layers.

### Priority

1. Exact numeric Prompt ID lookup
2. PostgreSQL full-text search
3. Category and tag filtering
4. Future semantic and hybrid search

The MVP does not depend on Elasticsearch or another external search engine.

Search is designed to support multilingual content, including Persian and Arabic normalization.

---

## Prompt Generation Architecture

Generation follows a controlled pipeline:

```text
User Description
        ↓
Input Validation
        ↓
Input Normalization
        ↓
Intent / Entity Extraction
        ↓
Prompt Blueprint
        ↓
Style Rules
        ↓
AI Provider
        ↓
Structured Output
        ↓
Schema Validation
        ↓
Quality Check
        ↓
Safety Check
        ↓
Final Prompt
```
The generated prompt structure can include:

- Subject
- Appearance
- Age descriptor
- Clothing
- Action
- Environment
- Location
- Composition
- Camera
- Lens
- Lighting
- Style
- Mood
- Color palette
- Quality
- Technical details
- Negative prompt

Generation is rate-limited and does not promise unlimited usage.

---

## Content Lifecycle

Public content follows a controlled lifecycle:

```text
DRAFT
  ↓
REVIEW
  ↓
PUBLISHED
```
Additional states include:

- UNPUBLISHED
- REJECTED
- TAKEDOWN

A prompt should not be published until required metadata, media, rights, moderation, and review requirements are satisfied.

---

## Media and Rights

Media is stored separately from prompt metadata.

Supported media roles include:

- Thumbnail
- Preview
- Full
- Original

Rights metadata is tracked for every relevant media asset.

Possible rights states include:

- UNKNOWN
- PENDING
- VERIFIED
- RESTRICTED
- REJECTED
- TAKEDOWN

The publication workflow is designed around the principle:

> No valid rights information, no publication.
> ---

## Security Principles

The project follows a zero-trust approach.

Key principles include:

- Row Level Security
- Least-privilege access
- Backend authorization
- Input validation
- Server-side secret management
- Rate limiting
- Prompt injection defense
- AI output validation
- Safety checks
- Audit logging
- Secure media upload validation
- HTTPS
- Minimal data collection

API keys and service credentials must never be embedded in the Android application or public web client.

---

## Privacy

The MVP follows data minimization principles.

Anonymous users can use the main public functionality without creating an account.

Local information such as favorites, recently viewed items, and copy history is stored locally where practical.

Analytics should collect only the minimum information required for product improvement and operational monitoring.

---

## Cost Control

The project is intentionally designed to operate at very low infrastructure cost during the MVP stage.

The current strategy is:

- Free-tier infrastructure where practical
- Small and efficient architecture
- No unnecessary microservices
- Server-side rate limiting
- Generation quotas
- Media optimization
- Thumbnail-first loading
- Caching
- Limited analytics payloads
- No paid infrastructure unless a real requirement appears

The project is initially targeted at a small user base and will scale based on actual usage.
---

## Repository Structure

```text
ai-prompt-platform/
├── android/
├── backend/
├── admin/
├── database/
├── scripts/
├── docs/
│   ├── architecture/
│   ├── api/
│   ├── database/
│   ├── security/
│   └── decisions/
├── .github/
│   └── workflows/
├── .gitignore
├── README.md
└── LICENSE
```
---

## Environment Strategy

The project uses three logical environments:

- Development
- Staging
- Production

Environment-specific configuration must never be committed as secrets.

Expected configuration files may include local environment files and Android local configuration, while example configuration files contain placeholders only.

---

## Branching Strategy

The main branch represents the primary code line.

Feature development should use feature branches:

```text
main
  └── feature/*
```
Changes should be reviewed before being merged into the main branch as the project workflow matures.
---

## Documentation

Important architectural and technical decisions are recorded under:

```text
docs/decisions/
```
The project uses Architecture Decision Records (ADRs) for significant decisions.

Current decision areas include:

- Backend platform
- Android architecture
- PostgreSQL search
- AI provider
- Local favorites
- Admin RBAC
- Media and rights management
---

## Implementation Strategy

Implementation is performed incrementally.

Each milestone follows:

```text
Build
  ↓
Run
  ↓
Test
  ↓
Review
  ↓
Fix
  ↓
Approve
  ↓
Next Milestone
```
The first major vertical integration target is Prompt `#563`:

```text
Database
   ↓
Backend API
   ↓
Android Repository
   ↓
ViewModel
   ↓
Compose UI
```
The first vertical slice must successfully display:
Prompt ID
Title
Image
Prompt text
---

## Current Foundation Milestone

### M0 — Foundation

Planned foundation tasks include:

- Repository setup
- Android project setup
- Android architecture
- Design system foundation
- Supabase project
- Database migrations
- RLS policies
- Storage
- Backend skeleton
- API foundation
- Admin skeleton
- Environment configuration
- Continuous Integration
- Seed data
- Health checks
- Integration test
- Foundation review

 ---

## Future Expansion

The architecture is designed to support future capabilities without requiring a fundamental redesign.

Potential future capabilities include:

- Video prompts
- Infographic prompts
- Semantic and hybrid search
- Image-to-prompt
- Voice-to-prompt
- Prompt remixing
- Model-specific prompt optimization
- Personalized recommendations
- Creator profiles
- Cloud-synchronized favorites
- Advanced prompt intelligence
- Virtual AI characters and virtual influencers

These capabilities are intentionally excluded from the MVP and will be introduced only when product validation, infrastructure capacity, and business requirements justify them.

---

## Product Language

The product is designed as a multilingual platform.

Supported application languages for the MVP:

- Persian
- English
- Arabic
- Turkish
- German
- Russian

The application UI supports both RTL and LTR layouts.

Prompt language is independent from the application UI language. Users may use a Persian interface while generating or viewing prompts in English, for example.

All user-facing strings must be localized through the Android resource system and must not be hard-coded inside UI components.

---

## Project Status

The project is currently in the implementation phase.

Completed product and architecture phases:

- Product Strategy & Final Scope
- Complete PRD
- UX / User Journey
- Screen-by-Screen Specification
- Design System
- Database / ERD
- Backend Architecture & API
- Search Architecture
- Android Architecture
- Generation / AI Architecture
- Admin Panel & Content Pipeline
- Security / Rights / Moderation

Current implementation milestone:

**M0 — Foundation**

The implementation is proceeding incrementally through validated milestones.

The first integration target is Prompt `#563`, which will validate the complete path from database to Android UI.
