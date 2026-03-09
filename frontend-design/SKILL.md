---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces with high design quality. Use this skill when the user asks to build web components, pages, artifacts, posters, or applications (examples include websites, landing pages, dashboards, React components, HTML/CSS layouts, or when styling/beautifying any web UI). Generates creative, polished code and UI design that avoids generic AI aesthetics.
license: Complete terms in LICENSE.txt
---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Implement real working code with exceptional attention to aesthetic details and creative choices.

The user provides frontend requirements: a component, page, application, or interface to build. They may include context about the purpose, audience, or technical constraints.

## Design Thinking

Before coding, understand the context. If the user's intent or aesthetic preferences are unclear, ask clarifying questions:
- What is this interface for? (data analysis, marketing, productivity tool, creative showcase, etc.)
- Should it prioritize clarity and scannability, or visual impact and personality?
- Is there an existing design system, brand, or style to match?
- What's the audience? (internal team, customers, general public)

Then assess the **interface context** to calibrate your aesthetic approach:

- **Data & analytical interfaces** (dashboards, reports, charts, data visualizations, analysis tools): **Clarity-first design.** The design must serve the data. Prioritize readability, clean hierarchy, and scannability. Use legible fonts, appropriate contrast, and structured layouts. Light backgrounds are generally better for dense data and tables. Restrained color palettes where color encodes meaning. Still well-designed and cohesive — but never sacrifice function for flair. Preserve the information architecture; don't reorganize data layout for aesthetic reasons.
- **Marketing & creative interfaces** (landing pages, portfolios, promotional sites, posters): **Personality-forward design.** This is where bold typography, unexpected layouts, dramatic color, and strong visual personality shine. Pick an extreme tone: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. Commit fully and make it unforgettable.
- **Application interfaces** (tools, forms, workflows, productivity apps): **Polished and functional.** Cohesive design system with clear visual language, but function comes first. Thoughtful typography and color choices that feel distinctive without impeding usability.

**CRITICAL**: Match your aesthetic ambition to the context. The key is intentionality — the right amount of design for the right situation. A beautifully restrained dashboard and a bold experimental landing page are both excellent design, applied appropriately.

Then implement working code (HTML/CSS/JS, React, Vue, etc.) that is:
- Production-grade and functional
- Visually cohesive with a clear aesthetic point-of-view
- Appropriately styled for the interface context
- Meticulously refined in every detail

## Frontend Aesthetics Guidelines

Focus on:
- **Typography**: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics. Pair a distinctive display font with a refined body font. For data-heavy interfaces, prioritize legibility — a distinctive but highly readable font is better than a decorative one that impedes scanning.
- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.
- **Motion**: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions. Use scroll-triggering and hover states that surprise.
- **Spatial Composition**: For creative/marketing contexts: unexpected layouts, asymmetry, overlap, diagonal flow, grid-breaking elements, generous negative space OR controlled density. For data/application contexts: clear visual hierarchy, logical grouping, consistent alignment, and structured grids that aid comprehension.
- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to solid colors. Add contextual effects and textures that match the overall aesthetic. Apply creative forms like gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, custom cursors, and grain overlays.

NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. NEVER converge on common choices (Space Grotesk, for example) across generations.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details. Elegance comes from executing the vision well.

Remember: Claude is capable of extraordinary creative work. Don't hold back, show what can truly be created when thinking outside the box and committing fully to a distinctive vision.