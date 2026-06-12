## 2024-06-12 - Adding descriptive alt text for complex data visualizations
**Learning:** In heavily contextual, static web reports, generic "alt text" attributes on data-heavy charts/maps actively degrade screen-reader accessibility, while purely decorative images without alt disrupt the DOM logic.
**Action:** When adding alt text to contextual data images, always integrate the surrounding prose descriptions into the alt attribute directly, providing screen-reader users with semantic parity to the visible text, and ensure both existing generic alts are replaced and missing alts are injected.
