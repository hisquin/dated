# ARKON SIGNAL — PRODUCT RESCUE, DESIGN OVERHAUL & COMPLETION

Act as a senior product designer, creative developer, and full-stack product engineer.

You have been given the existing source code for **ARKON SIGNAL**, a product built under ARKONMADE.

Your mission is to take the existing implementation from incomplete to production-ready.

This is NOT a greenfield project. Do not rebuild it from scratch, replace its architecture unnecessarily, or discard working functionality.

## 1. PRODUCT CONTEXT

ARKON SIGNAL is an engineering assessment tool by ARKONMADE.

It helps founders, businesses and product teams clarify their ideas, products and technical challenges through a guided assessment.

The result is a structured Engineering Readiness Report containing:

- Problem and opportunity summary.
- Requirements and product considerations.
- Proposed solution direction.
- Recommended engineering approach.
- Technical dependencies and risks.
- Suggested implementation phases.
- Recommended next steps.

Its commercial purpose is to demonstrate ARKONMADE's engineering thinking and generate qualified project enquiries.

ARKONMADE is positioned as a **Forward Design Engineering firm** spanning:

- Product Engineering.
- Systems Engineering.
- Embedded Engineering.

The product must demonstrate these capabilities through its experience, not merely describe them.

## 2. FIRST: AUDIT BEFORE MODIFYING

Before writing code:

1. Inspect the entire project structure.
2. Identify the framework, dependencies and architecture.
3. Inspect every page, component and layout.
4. Understand the assessment flow and its underlying logic.
5. Inspect report generation and print styling.
6. Inspect email and WhatsApp integrations.
7. Identify incomplete features, broken interactions, placeholders and technical debt.
8. Identify responsive design problems and accessibility issues.

Create a concise internal audit and implementation plan.

Preserve working functionality. Avoid unnecessary dependencies and architectural changes.

Do not claim that something works unless you have tested it.

## 3. DESIGN OVERHAUL — AS-BUILT DIRECTION

The existing interface must receive a serious design-quality review.

Use ARKONMADE's AS-BUILT creative direction:

**Core idea:** Engineering clarity, precision, substance and transparency.

Visual language:
- Editorial minimalism.
- Architectural and engineering documentation.
- Strong typography and deliberate hierarchy.
- Disciplined grid systems.
- Precise spacing and alignment.
- Restrained borders and technical annotations.
- Purposeful negative space.
- Strong contrast and restrained color.
- Sophisticated interactions.

Proposed palette:
- Basalt: #16181A
- Mist: #F2F0EB
- Ash: #D9D6CE
- Slate: #5B6066
- Ember: #B53A14

Typography:
- Newsreader for expressive editorial moments.
- Geist Sans for interface and body text.
- Geist Mono for technical labels, data and annotations.

Do not force all fonts into every section. Use typography with discipline.

Avoid:
- Generic AI SaaS aesthetics.
- Excessive rounded cards.
- Unnecessary gradients.
- Glassmorphism.
- Random decorative shapes.
- Generic dashboard templates.
- Excessive icons.
- Overused animation.
- Stock illustrations that add no meaning.

The interface should feel like a serious engineering instrument, not a generic online questionnaire.

## 4. USER EXPERIENCE

Review and refine the entire journey:

**Landing page → Start assessment → Complete assessment → Generate report → Review report → Contact ARKONMADE.**

The experience should be clear and focused.

Assessment requirements:
- Preserve the existing four-step assessment if it is structurally sound.
- Make progress and remaining steps obvious.
- Ensure questions are understandable and purposeful.
- Provide useful validation and error states.
- Preserve answers when navigating backwards.
- Ensure the experience works well on mobile.
- Avoid unnecessary friction.

Report requirements:
- Present the output as a professional engineering document.
- Make the findings easy to scan.
- Use clear sections and meaningful hierarchy.
- Ensure recommendations follow logically from submitted answers.
- Distinguish user-provided information from generated recommendations.
- Do not fabricate technical certainty.
- Make the report print-friendly and suitable for sharing.

The report should feel like something a real engineering consultancy would deliver.

## 5. GSAP, SCROLLTRIGGER AND LENIS

Integrate GSAP and ScrollTrigger where they materially improve the experience.

Potential applications:
- Carefully staged hero entrance.
- Subtle section reveals.
- Controlled staggered text and content.
- Progress transitions.
- Refined report presentation.
- Purposeful micro-interactions.

Integrate Lenis for smooth scrolling if compatible with the existing framework and application structure.

Technical requirements:
- Correctly synchronize Lenis with GSAP ScrollTrigger.
- Use proper lifecycle cleanup in React.
- Avoid duplicated animation initialization.
- Respect prefers-reduced-motion.
- Ensure mobile scrolling remains natural.
- Avoid scroll hijacking.
- Do not animate every element.
- Keep animations performant and subtle.

Animation must support the experience, not compete with it.

## 6. FUNCTIONAL COMPLETION

Inspect and finish:

- Four-step assessment.
- Progress tracking.
- Answer validation.
- Answer persistence during navigation.
- Deterministic report generation.
- Report presentation.
- Print/PDF functionality through browser printing.
- Email enquiry action using kampusagency@gmail.com, if that is the configured intended address.
- WhatsApp enquiry action.

The WhatsApp number has not yet been supplied.

Do not invent a number or leave a misleading nonfunctional WhatsApp action. Make it easy to configure later and present an appropriate fallback until configured.

For email, verify the actual implementation. Do not pretend a mailto link is a backend email delivery service.

Do not introduce authentication, payments, a database, an admin dashboard or an AI API unless the existing implementation genuinely requires one.

## 7. RESPONSIVENESS AND ACCESSIBILITY

Test:
- Desktop.
- Tablet.
- Mobile.

Check:
- Navigation.
- Typography and wrapping.
- Layout overflow.
- Form usability.
- Touch targets.
- Keyboard navigation.
- Focus states.
- Contrast.
- Screen reader labels.
- Reduced motion.
- Print layout.

## 8. QUALITY ASSURANCE

The existing project reportedly has 18 automated tests passing. Do not assume that means the product is complete.

Run the available tests after modifications.

Also test the real browser journey:

1. Open landing page.
2. Start assessment.
3. Complete all steps.
4. Navigate backwards and forwards.
5. Generate report.
6. Check report accuracy and formatting.
7. Test print.
8. Test email action.
9. Test WhatsApp fallback.
10. Test mobile layout.
11. Check browser console for errors.
12. Check animation and scrolling behavior.

Fix issues you discover.

If browser testing tools are unavailable, state that explicitly and provide a precise manual test checklist.

## 9. IMPLEMENTATION RULES

- Work directly in the supplied codebase.
- Preserve existing working architecture.
- Do not replace working components without a reason.
- Avoid unnecessary dependencies.
- Keep code readable and maintainable.
- Do not introduce fake data or fake functionality.
- Do not leave TODOs for features you can reasonably complete.
- Do not claim completion without verification.
- Do not stop after producing an audit or mockup. Implement the improvements.

Prioritize a coherent, finished product over unnecessary complexity.

## 10. FINAL DELIVERABLE

When finished, provide:

1. Summary of the original problems discovered.
2. Summary of design improvements.
3. Summary of functional improvements.
4. Dependencies added or removed.
5. Tests executed and their results.
6. Remaining limitations or missing configuration.
7. Exact instructions to run and deploy the completed project.

**FINAL STANDARD**

ARKON SIGNAL should look and behave like a polished product created by a serious Forward Design Engineering firm.

It must communicate clarity, competence and technical confidence within the first few seconds.

Do not merely make it prettier. Make it more coherent, more usable, more credible and more complete.