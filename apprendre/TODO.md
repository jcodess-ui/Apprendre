# ServicePath LMS — ToDo

## Responsive course dashboard — complete
- [x] Light-mode enterprise LMS with cool-gray/slate background (#F4F7FA), white elevated cards, charcoal typography, minimalist line icons, cyan-blue actions, and clean status indicators.
- [x] Slim dark-charcoal (#33373D) navigation rail with line icons and active/hover states; mobile navigation becomes a touch-friendly slide-out drawer below 768px.
- [x] Header includes course location/status, functional course search, a continue-learning action, and learner profile pill.
- [x] Dashboard reports modules completed, deck slide progress, assessment-based activity mastery, recent lesson completions, and a topic-mastery breakdown derived from completed modules. No fake notifications, social feeds, lorem ipsum, or redundant controls.
- [x] Dashboard, lesson reader, slide deck, and activities use stacked/mobile layouts and touch-sized controls at narrow widths.

## Six structured lesson modules — complete
- [x] Six readable lesson views cover distributed-service foundations; REST constraints, HTTP semantics, resource URIs and HATEOAS; SOAP envelope, WSDL, WS-* standards and ACID; REST/SOAP trade-offs and protocol choice; design-first/code-first and OpenAPI 3.2; and hybrid enterprise integration strategy.
- [x] Lessons include HTTP, JSON/HATEOAS, SOAP XML, OpenAPI YAML, comparison tables, and structured explanations based on the supplied curriculum.
- [x] “Mark lesson complete” toggles completion and persists it in localStorage.

## Study presentation deck and exports — complete
- [x] Eleven-slide study deck covers all six modules with concise bullets, comparison/decision content, and speaker/study notes.
- [x] Previous/next buttons, keyboard arrows/space, touch swipe, slide progress, slide selection, and full-screen mode are implemented.
- [x] Browser-generated downloadable PPTX and PDF exports are generated from deck slide content; exporter libraries load on demand.

## Domain-specific interactive activities — complete
- [x] Activity 1 presents core banking ACID transfer, high-throughput mobile backend, and legacy EHR scenarios; learners select protocol, security, and contract and receive an immediate justification.
- [x] Activity 2 evaluates CRUD operations against resource-oriented endpoints and explains safety/idempotency, including refactoring an RPC-style GET /adduser URL.
- [x] Activity 3 asks learners to inspect SOAP Envelope/Header/Body/Fault and OpenAPI paths/components/schemas/securitySchemes, with immediate review notes.
- [x] Activity 4 provides a six-question scored diagnostic spanning the course, immediate per-question explanations, optional five-minute timer, retake, and score persistence/dashboard sync.

## Delivery — complete
- [x] Route manifest at `/manus-routes.json` declares the implemented `/` route; TypeScript check and static production build pass; HTTP checks return 200 for the LMS, route manifest, and brand mark.

## Apprendre branding and name-first access — complete
- [x] Rebrand the LMS, browser tab title, navigation, and course footer as “Apprendre.”
- [x] Before showing course content, require a non-empty learner name, personalize the profile and dashboard greeting, and store the entered name locally in the browser so it persists on return.


## BioForge-inspired full UI/UX redesign — complete
- [x] Apply the user-provided BioForge reference’s cool steel/slate palette, charcoal framed surfaces, precise typography, restrained orange action accents, and subtle orbital/network motifs across the Apprendre access gate, dashboard, lesson reader, presentation deck, and activities while preserving the existing course interactions and responsive layouts.


## Supplied Apprendre logo integration — complete
- [x] Use the uploaded navy “A” logo in the sidebar and name-entry screen, provide a transparent-background web asset, update the site favicon, and point project-level logo metadata at the uploaded logo.


## Logo palette clarification — complete
- [x] Restore the prior slate-and-orange UI palette; recolor the supplied “A” mark to warm ivory and set it on orange contrast badges in the sidebar and name-entry screen; update the platform logo URL.
