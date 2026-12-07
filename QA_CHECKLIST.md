# QA & Accessibility Verification Matrix (`INVISIBLE`)

## Automated Verification
| Suite | Scope | Command |
|---|---|---|
| Unit Tests (`src/__tests__/gapEngine.test.ts`) | Gap formula, $k=5$ privacy masking, auto-quarantine threshold, filter/sort exclusions | `npm.cmd test` |
| User Journeys + `axe-core` (`src/__tests__/userJourneys.test.tsx`) | 6 end-to-end journeys (newcomer RSVP, privacy leak check, rate-limited signal, NGO gap closure, 2-report quarantine & restore, WCAG audit) | `npm.cmd test` |
| TypeScript & Production Build | Strict TS check (`tsc --noEmit`) + Vite bundle | `npm.cmd run build` |
| Playwright E2E Spec (`e2e/user-journeys.spec.ts`) | Real browser verification template | `npx.cmd playwright test` |

## Accessibility Standards (WCAG 2.1 AA)
- **Keyboard Parity for Map:** `Accessible List` toggle exposes the exact same gap metrics and activity actions via a semantic `<table>` (`<caption>`, `<th scope="col">`) and keyboard-navigable cards.
- **Colorblind-Safe Visuals:** Gap severity uses Purple (`▲`), Amber (`◆`), Teal (`●`), and Slate (`⛨`)—never relying on color alone.
- **Senior & Low-Vision Controls:** `Large Text` (`19px` root scale, `48px` tap targets) and `High Contrast` mode in the header.
- **Modals & Live Announcements:** All dialogs use `role="dialog"`, `aria-modal="true"`, Escape key closing, and `aria-live="polite"` status toasts.
