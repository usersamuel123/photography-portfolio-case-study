# Photography portfolio
**01 / Editorial web design · frontend prototype**

A visual-first website concept for an independent photographer, pairing a curated public portfolio with a lightweight content-management prototype.

### The design challenge
Photography should lead the interface. Navigation, typography and information hierarchy support the images without competing with them. A second challenge is making the portfolio manageable without turning the public experience into an admin interface.

### Project scope
- Public-facing portfolio and project gallery.
- Project and image browsing with category/filter controls.
- Prototype administration for gallery content, projects and messages.
- Browser-based demonstration of content management.

### Experience architecture
```mermaid
flowchart LR
  A[Visitor] --> B[Portfolio]
  B --> C[Project gallery]
  C --> D[Contact]
  E[Editor] --> F[Admin prototype]
  F --> G[Gallery and projects]
  F --> H[Messages]
```

### Implementation
HTML, CSS and JavaScript; local browser storage for prototype administration. The prototype explores both presentation and editorial workflows; it is not represented as a deployed production CMS.

### Portfolio note
This is an anonymized case study by Samuele Giovanni Lana. The original source, photos, identity, client details, private messages and any credentials remain unpublished. The diagram is an explanatory abstraction, not a screenshot or a deployable copy of the original project.

### Selected work
- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)
