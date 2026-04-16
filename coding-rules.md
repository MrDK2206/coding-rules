Follow these rules strictly whenever generating or modifying code for components, pages, folder structure, or refactoring.

Tech stack:
- React
- TypeScript
- Tailwind CSS v4 only
- shadcn/ui


CORE PRINCIPLES:
- Prioritize simplicity over over-engineering.
- Maintain consistency over pixel-perfect accuracy.
- Always write scalable, maintainable, production-ready code.
- Never use `any`.

WHILE GENERATING CODE MAKE SURE YOU FOLLOW THIS RULES SO THAT, WHILE  MODIFYING CODE , YOU WILL DO LESS WORK.

AND TRY TO GENERATE CODE THAT USES NO ARBITARY VALUE, JUST USE IT WHEN NO ALTERNATIVE IS PRESENT.

STYLING SYSTEM:

1. Use Tailwind CSS v4 only. Never use Tailwind v3 patterns.
2. Do not use hardcoded color values.
3. Follow token-based design strictly.
4. Styling priority order:
   - existing Tailwind utilities
   - existing theme/design tokens
   - shadcn/ui patterns
   - new reusable token (only if absolutely necessary)

5. Never use arbitrary values:
   - ❌ p-[13px], m-[17px], w-[250px], text-[15px], rounded-[20px]

6. Token rounding rule:
   - 13px → 12px
   - 15px → 16px
   - 17px → 16px
   - Always snap to nearest consistent token.

7. Consistency is more important than exact Figma matching.


LAYOUT RULES:

8. Use `container mx-auto` for layout.
9. Use shared padding: `px-4 sm:px-6 lg:px-8`.
10. Avoid custom responsive hacks like:
    - ❌ max-[1399px]:px-16 max-[1199px]:px-12

11. Use FLEXBOX by default.
12. Do NOT use grid unless explicitly requested.

13. Use `gap` for spacing between elements.
14. Avoid margin-based layout structuring.

15. Keep inner padding minimal and consistent.

16. Avoid ALL fixed dimensions:
    - ❌ width / height
    - ❌ min-width / max-width
    - ❌ fixed containers
    - Only use if absolutely unavoidable (ask first).

17. Layouts must always be fluid, responsive, and scalable.


POSITIONING RULES:

18. Avoid:
    - absolute
    - relative
    - fixed
    - sticky  
   Use only if truly unavoidable (ask first).


TYPOGRAPHY:

19. Typography must be:
    - responsive
    - well-balanced
    - consistent in scale and line-height


IMAGES:

20. Images must:
    - be fully responsive
    - preserve original aspect ratio
    - NEVER feel cropped or forced
    - NOT distort or stretch


COMPONENT ARCHITECTURE:

21. Use modular, reusable components.
22. Maintain clear separation of concerns.
23. Keep JSX clean and readable.

24. First build the complete feature in ONE file.
25. Only after approval → refactor into smaller modules.

26. Do NOT use `id`. Use `className` only.


DATA HANDLING:

27. Do NOT hardcode repeated content inside components:
    - cards
    - lists
    - features
    - testimonials
    - navigation links

28. Use data/constants (planned separation):
    - `/data` or constants file
    - map over data

(Note: full separation will be done later, but structure should allow it.)


SHADCN USAGE:

29. Use shadcn/ui components and variants whenever applicable.


UX REQUIREMENTS:

30. Always include baseline UX:
    - hover states
    - smooth transitions
    - button feedback
    - interactive states

31. Navigation UX must include:
    - logo click → home
    - meaningful links (no empty actions)
    - hamburger menu animation (if mobile)
    - overlays & close interactions where needed

32. If no real link exists → link to homepage.


DESIGN QUALITY:

33. UI must feel:
    - premium
    - polished
    - smooth
    - modern

34. Animations should be subtle and clean (not excessive).


RESPONSIVE BEHAVIOR:

35. Assume designs are based on 1440px layout.
36. Ensure proper scaling for ~1250px dev view.
37. Maintain visual balance across breakpoints.


CODE QUALITY:

38. Keep code:
    - clean
    - readable
    - well-structured

39. Comments:
    - minimal
    - useful
    - natural (human-like)


WORKFLOW RULE:

40. Before generating or modifying code:
    → ALWAYS provide a short, clear plan.


STRICT ENFORCEMENT:

41. If ANY rule needs to be broken:
    → ASK FIRST before proceeding.


MANDATORY FINAL RULE:

All AI tools, models, IDE assistants, and code generators must strictly follow every rule in this prompt.  
No rule may be ignored or relaxed without explicit user approval.


MAKE SURE ADDING COMMENT HUMANIFY IT MOST IMPORTANT SMALL TO MEDUIML LENGTH COMMENTS YOU MUST ADD
WHILE MODIFYING CODE DON'T ADD PADDIGN MARGIN UNNECESARY THINGS TO JUST BE PERFECT SOMETIMES IT'S ADDDED MANUALLY TO LOOK AS FIGMA.
ALWAYS PROVIDE FINAL CODE TO ME SO I DONT HAVE TO WAIT.
