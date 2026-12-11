# UI/UX Design Guidelines & System

## 1. Core UX Principles
- **Clarity Over Cleverness:** Prioritize intuitive navigation and clear labels over decorative complexity.
- **Consistency:** Reuse established UI patterns, spacing, and terminology across all screens.
- **Feedback & States:** Every interactive element must provide clear visual feedback for `default`, `hover`, `active`, `focus`, `disabled`, and `loading` states.
- **Accessibility (a11y):** Maintain a minimum WCAG AA contrast ratio (4.5:1 for normal text), support keyboard navigation, and include descriptive `aria-label` attributes.
- **Error Prevention:** Validate inputs inline with helpful, human-readable recovery messages rather than generic error codes.

---

## 2. Visual & UI Tokens

### Color Palette
- **Primary Brand:** `#2563EB` (Actions, primary buttons, active states)
- **Secondary / Accent:** `#0D9488` (Highlights, badges)
- **Background (Surface):** `#FFFFFF` (Light) / `#0F172A` (Dark)
- **Card / Elevated Surface:** `#F8FAFC` (Light) / `#1E293B` (Dark)
- **Text Primary:** `#0F172A` (Light) / `#F8FAFC` (Dark)
- **Text Muted:** `#64748B`
- **Semantic States:**
  - Success: `#16A34A`
  - Warning: `#D97706`
  - Error: `#DC2626`

### Typography
- **Font Family:** `Inter`, system-ui, -apple-system, sans-serif
- **Scale:**
  - `H1`: 2rem (32px) / Bold / Line-height 1.2
  - `H2`: 1.5rem (24px) / SemiBold / Line-height 1.3
  - `H3`: 1.25rem (20px) / SemiBold / Line-height 1.4
  - `Body`: 1rem (16px) / Regular / Line-height 1.5
  - `Caption / Helper`: 0.875rem (14px) / Regular / Line-height 1.4

### Spacing & Layout (8px Grid)
- **Base Unit:** `4px` / `8px` increments (`4, 8, 12, 16, 24, 32, 48, 64`)
- **Border Radius:**
  - Inputs & Buttons: `8px`
  - Cards & Modals: `12px`
  - Pills & Avatars: `9999px`
- **Breakpoints:**
  - Mobile: `< 640px`
  - Tablet: `640px – 1024px`
  - Desktop: `> 1024px`

---

## 3. Component Standards
- **Buttons:** Minimum touch target of `44x44px`. Use one primary CTA per view; pair destructive actions with a confirmation step.
- **Forms & Inputs:** Always pair inputs with visible labels (never rely solely on placeholder text). Group related fields logically.
- **Navigation:** Keep top-level navigation to 5–7 items maximum. Highlight the active route clearly.
- **Empty & Loading States:** Use skeleton loaders instead of full-page spinners where possible; provide actionable guidance on empty screens.

---

## 4. User Flows & Wireframe Notes
- **Primary Goal:** [Describe the main task the user comes to complete]
- **Entry Point:** [Landing page / Dashboard / Login]
- **Happy Path:** `Step 1` -> `Step 2` -> `Confirmation`
- **Edge Cases:** [Offline mode, empty data, unauthorized access]# UI/UX Design Guidelines & System

## 1. Core UX Principles
- **Clarity Over Cleverness:** Prioritize intuitive navigation and clear labels over decorative complexity.
- **Consistency:** Reuse established UI patterns, spacing, and terminology across all screens.
- **Feedback & States:** Every interactive element must provide clear visual feedback for `default`, `hover`, `active`, `focus`, `disabled`, and `loading` states.
- **Accessibility (a11y):** Maintain a minimum WCAG AA contrast ratio (4.5:1 for normal text), support keyboard navigation, and include descriptive `aria-label` attributes.
- **Error Prevention:** Validate inputs inline with helpful, human-readable recovery messages rather than generic error codes.

---

## 2. Visual & UI Tokens

### Color Palette
- **Primary Brand:** `#2563EB` (Actions, primary buttons, active states)
- **Secondary / Accent:** `#0D9488` (Highlights, badges)
- **Background (Surface):** `#FFFFFF` (Light) / `#0F172A` (Dark)
- **Card / Elevated Surface:** `#F8FAFC` (Light) / `#1E293B` (Dark)
- **Text Primary:** `#0F172A` (Light) / `#F8FAFC` (Dark)
- **Text Muted:** `#64748B`
- **Semantic States:**
  - Success: `#16A34A`
  - Warning: `#D97706`
  - Error: `#DC2626`

### Typography
- **Font Family:** `Inter`, system-ui, -apple-system, sans-serif
- **Scale:**
  - `H1`: 2rem (32px) / Bold / Line-height 1.2
  - `H2`: 1.5rem (24px) / SemiBold / Line-height 1.3
  - `H3`: 1.25rem (20px) / SemiBold / Line-height 1.4
  - `Body`: 1rem (16px) / Regular / Line-height 1.5
  - `Caption / Helper`: 0.875rem (14px) / Regular / Line-height 1.4

### Spacing & Layout (8px Grid)
- **Base Unit:** `4px` / `8px` increments (`4, 8, 12, 16, 24, 32, 48, 64`)
- **Border Radius:**
  - Inputs & Buttons: `8px`
  - Cards & Modals: `12px`
  - Pills & Avatars: `9999px`
- **Breakpoints:**
  - Mobile: `< 640px`
  - Tablet: `640px – 1024px`
  - Desktop: `> 1024px`

---

## 3. Component Standards
- **Buttons:** Minimum touch target of `44x44px`. Use one primary CTA per view; pair destructive actions with a confirmation step.
- **Forms & Inputs:** Always pair inputs with visible labels (never rely solely on placeholder text). Group related fields logically.
- **Navigation:** Keep top-level navigation to 5–7 items maximum. Highlight the active route clearly.
- **Empty & Loading States:** Use skeleton loaders instead of full-page spinners where possible; provide actionable guidance on empty screens.

---

## 4. User Flows & Wireframe Notes
- **Primary Goal:** [Describe the main task the user comes to complete]
- **Entry Point:** [Landing page / Dashboard / Login]
- **Happy Path:** `Step 1` -> `Step 2` -> `Confirmation`
- **Edge Cases:** [Offline mode, empty data, unauthorized access]