# Fabio Danese — Photography portfolio

**01 / Editorial web design · frontend architecture · interactive original prototype**

A visual-first website concept for an independent photographer, pairing a curated public gallery with a lightweight editorial workspace.

> **Portfolio disclosure:** This repository contains the original public-facing frontend of the private prototype, with its existing visual design, brand presentation, copy and public image URL references retained. It is an unofficial portfolio demonstration, not the photographer's official website or a claim that the prototype was deployed for a client. Authentication, contact submissions and private example records have been adapted for public demonstration; no production backend, real inbox or credentials are included.

## Explore the original frontend

- [Open the navigable portfolio](https://usersamuel123.github.io/photography-portfolio-case-study/)
- [Open the demo editor](https://usersamuel123.github.io/photography-portfolio-case-study/login.html)
- [View the original public portfolio HTML](index.html)
- [View the demonstration login](login.html)
- [View the gallery management prototype](dashboard.html)

The website is a static HTML/CSS/JavaScript prototype. The public portfolio preserves the original composition and interaction logic; the editor is an isolated, browser-local demonstration.

## The design challenge

Photography is the primary content, not decoration. A portfolio should let each collection establish its own visual rhythm while providing enough contextual navigation to help visitors move between subjects and individual projects. The same product also needs a distinct editing surface where administrative density can take priority over public presentation.

| Public gallery | Editorial workspace |
| :--- | :--- |
| Visual exploration and creative identity | Content organization and operational clarity |
| Large imagery and expressive typography | Familiar navigation, cards and status cues |
| Collection browsing, lightbox, contact | Gallery maintenance and sample-message review |

## Design language and UX rationale

- **Editorial typography:** Cormorant Garamond establishes expressive, large-scale display headings; Inter supports navigation, labels and controls.
- **Restrained colour:** neutral light surfaces, charcoal typography and muted metallic accents allow image content to establish the main visual tone.
- **Asymmetrical composition:** a dominant image pairs with a secondary image on wide screens; proportion and overlap create editorial sequencing instead of an identical catalogue grid.
- **Progressive metadata:** project metadata appears through interactive treatments. The presentation remains quiet until the visitor engages with a project.
- **Adaptive navigation:** on smaller screens, the vertical sidebar shifts to a scrollable top arrangement and the secondary image gives way to a focused primary image.
- **Focused viewing:** the full-screen image viewer reduces other interface elements. Keyboard and touch navigation are included in the original implementation.
- **Editor separation:** the editor prototype is distinct from the visitor-facing portfolio, keeping administrative concerns out of the public interface.

## Information architecture

```mermaid
flowchart TD
    V[Visitor] --> P[Public portfolio]
    P --> C[Collections]
    C --> G[Gallery]
    G --> L[Image lightbox]
    P --> I[About and contact information]
    I --> E[Simulated contact interaction]
    A[Editor preview] --> S[Demo entry]
    S --> D[Management workspace]
    D --> U[Local image and project examples]
    D --> M[Review synthetic messages]
```

### Visitor journey

1. Locate the collection navigation and choose a photographic subject.
2. Browse the original portfolio composition and switch between images.
3. Open an image in a focused viewing mode.
4. Explore supporting information and contact interaction. The contact form is a simulation and does not transmit or retain visitor details.

### Editorial journey

1. Open the demonstration editor through the separate login page; no real username or password is required.
2. Review overview information and open gallery or message areas.
3. Add a local example image to a category and manage those examples.
4. Review synthetic message state. The original implementation's local editor and public gallery are not represented as a synchronized production CMS.

## Implementation breakdown

| Layer | Implementation |
| :--- | :--- |
| Frontend | Three HTML pages: public portfolio, demonstration login and editor dashboard |
| Presentation | Original CSS custom properties, typography hierarchy, grid and flex layouts, media queries |
| Gallery interaction | Vanilla JavaScript; category / navigation logic, image viewer, keyboard and touch listeners |
| Administration | Category selection, file input with FileReader, gallery cards, removal controls and message read/unread states |
| Persistence | Namespaced local browser storage for demo state only |
| Deployment | Static frontend preview on GitHub Pages; no production backend or account system |

## Public-release safeguards

- The original CSS and public visual references are preserved; no external photographs were downloaded or copied into this repository.
- The login is a **demo entry**, not authentication. Credentials have been removed; the preview uses a generic local demonstration identity.
- The sample inbox contains fictional entries only. Real contact details entered through the demonstration form are not retained, and no contact request is transmitted.
- Example gallery files stay in the visitor's browser; no file is uploaded to an external server. Do not select private or confidential files.
- Public-facing contact links, brand labels and visual material are shown as part of the source prototype. The case study does not imply official affiliation, endorsement, verified customer outcomes or a production launch.

## Limits and production next steps

The original website is a design and frontend prototype, not an operating photography service. Browser-local state is unsuitable for production authentication, secure multi-user media storage or real customer communication. A production version would require server-side authorization, persistent media and metadata services, a secured contact workflow, accessibility review, responsive image optimization and verified release approval.

The externally hosted image references remain dependent on the original hosts, and those underlying photographs, brand elements and fonts remain subject to their respective owners' rights. The repository does not grant a licence to redistribute third-party assets.

## Authorship and selected work

Portfolio case study by **Samuele Giovanni Lana**.

- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[All original portfolio projects](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
