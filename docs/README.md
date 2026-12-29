# Mohamed Elhosiny · Portfolio · Engineering guide

[Back to the project](../README.md)

A Next.js portfolio for AI engineering projects in language, audio and computer vision.

## Local setup

Use the committed lockfile. From the root run `npm ci`, then `npm run dev`. Open the address printed by the development server. Run `npm run lint` and `npm run build` before release.

## Architecture

```mermaid
flowchart TD
    N0["Portfolio data"]
    N0 --> N1["Next.js routes"]
    N1 --> N2["Section components"]
    N2 --> N3["Motion and scroll transitions"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N3 result
```

### [`src/data/portfolio.ts`](../src/data/portfolio.ts)

Update project summaries, slugs and repository links here. Keep slugs stable for returning readers.

### [`src/app`](../src/app)

Check the route using each data item. Verify server-rendered content before adding motion.

### [`src/components`](../src/components)

Navigation, reusable motion primitives and the neural background share this directory. Check gsap-transitions.tsx for scroll timing.

## Verification workflow

1. Open each featured repository.
2. Tab through navigation and verify the focus order.
3. Check small screens and reduced motion.
4. Preview the production build with npm start.
