# StudentBookSwap: design rationale

This document explains the interface redesign and links each decision to Nielsen's 10 usability heuristics and the Gestalt principles of perception. Paths in brackets point to where each idea lives in the code.

## Concept: "library binding"

The old interface used a purple gradient and rounded white cards. It looked like a generic dashboard template and said nothing about books. The redesign borrows from the real world of the product: library shelves and cloth book bindings.

| Token | Value | Use |
|---|---|---|
| Binding green | `#1F5C4A` | Primary actions, active navigation, completed steps |
| Saffron ribbon | `#E3A33A` | Things that need attention: requests to answer, "Rate" buttons, focus ring |
| Stamp blue | `#3C4FA6` | "In progress": the current step of an exchange, info messages |
| Brick | `#A4443A` | Destructive actions, declined requests |
| Ink | `#1D2A2E` | Text |
| Paper | `#F3F5F1` | Page background (a cool grey-green, not cream) |

**Type.** Literata (made for long-form reading) is used for headings, with IBM Plex Sans for interface text. In Arabic these switch to Amiri (classical book Naskh) and IBM Plex Sans Arabic. All fonts and icons are bundled in `static/`, so the app works with no internet access.

**Signature element.** Books without a photo get a generated typographic cover in one of six binding colours, so the browse page looks like a shelf of real books (`_macros.html → cover`). The type scales to fit the longest word in the title. Everything else on the page stays quiet so the books stand out.

**Shape hierarchy.** Books have crisp 3px corners, panels 12px, and badges are fully round. Radius signals what kind of object something is.

## Nielsen's 10 heuristics

### 1. Visibility of system status
- Every exchange shows a three-step **progress line**: Requested → Waiting for reply / Accepted → Meet and swap / Completed, with the current step highlighted (`_macros.html → steps`).
- Status **badges** use one colour per state everywhere: waiting is saffron, accepted is blue, completed is green, declined is brick.
- **Counts** appear in the navigation: unread notifications on the bell, and requests to answer next to "Exchanges".
- **Toast messages** confirm every action ("Book listed. It is now on the shelf.") and auto-hide, except errors, which stay until dismissed (`_flash.html`).
- **Loading state:** buttons show a spinner and disable themselves while a form is sending, which also prevents double submits (`app.js`).
- The chat shows when the other person is **typing**.
- Times read as "3 hours ago" instead of raw timestamps, and chat times show in the student's own time zone.

### 2. Match between system and the real world
- Plain student language: "List a book", "Request this book", "Meet and swap", "Mark as completed", "Rate Aisha". Database terms like "transaction" or "initiator" never appear.
- Book conditions come with descriptions, for example "Good: some wear, all pages intact".
- The shelf metaphor (covers, "On your shelf", "Already swapped") and culturally fitting copy ("Salaam, Yusuf", meeting "after Asr").
- Full Arabic with right-to-left layout, Arabic punctuation (،) and Arabic number agreement in plural messages.

### 3. User control and freedom
- Every form has **Cancel**. Every confirmation dialog has **Go back**.
- Pending requests can be **cancelled** at any time before the owner replies.
- Browse filters appear as **removable chips**, plus "Clear all".
- The "How swapping works" guide can be **hidden** permanently.
- Links that lead back where you came from ("Back to browse", "My books").

### 4. Consistency and standards
- One shared layout (`base.html`) and one component library (`_macros.html`) for every page. The old version had 16 separately styled pages, and the chat used a different dark theme.
- Each action keeps its name through the whole flow: the button "List this book" produces the toast "Book listed".
- One button hierarchy: green = main action, white = secondary, ghost = minor, brick outline = destructive.
- Standard web conventions: logo returns home, bell for notifications, avatar for the account menu, tabs with arrow-key support.

### 5. Error prevention
- Destructive or irreversible actions (delete book, decline, cancel, ban, delete user, mark completed) open a **confirmation dialog that explains the consequence**. For example, "Do this only after the books have changed hands…".
- Required fields are marked with *, and browsers validate them before sending (email format, minimum password length).
- Photo pickers accept only images and check size before uploading.
- You can only offer your *own available* books, chosen from a visual list rather than typed in.
- A book in an accepted exchange can't be deleted. Duplicate requests are blocked.

### 6. Recognition rather than recall
- Book thumbnails appear wherever a book is mentioned: requests, exchanges, chat, review and admin.
- The book form shows a **live cover preview** that updates as you type, and photos preview before upload.
- The person, their university and rating appear next to every request.
- The chat header always shows which books are being swapped and the current step.
- The city field suggests cities already in use.

### 7. Flexibility and efficiency of use
- Press **/** on any page with a search box to jump to it.
- **Enter** sends a chat message.
- Accept or decline requests directly from the home page without opening another page.
- Notifications link straight to the related chat or exchange.
- Browse can sort by newest, title or best-rated owners.
- A bottom tab bar on phones puts the main actions within thumb reach.

### 8. Aesthetic and minimalist design
- The home page shows only what matters now: requests waiting for you, exchanges in progress, and new books.
- Empty sections are hidden rather than shown as blank boxes.
- One bold element (the covers). Everything else uses a restrained palette and plenty of white space.
- Icons always come with text labels, never alone.

### 9. Help users recognise, diagnose and recover from errors
- Error messages say what happened and what to do. For example, "This email is already registered. Log in instead, or use another email."
- The registration form **keeps what you typed** after an error.
- Error pages (400/403/404/413) explain the likely cause and offer "Go back" and "Go to home".
- Chat send failures show a clear message instead of failing silently.

### 10. Help and documentation
- A **Help page** (`/help`) covers the four steps of a swap, what each status means, a condition guide, and an FAQ.
- A dismissible **"How swapping works"** guide appears on the home page for new students.
- Empty states always say what to do next and offer the button to do it.
- Hints sit under form fields where a choice needs explaining.

## Gestalt principles

| Principle | Where it is applied |
|---|---|
| **Proximity** | Form fields are grouped into sections ("About the book", "Condition", "Cover photo"). A book's author, city and condition sit tightly under its title. Chat messages are grouped by day. |
| **Similarity** | The same colour always means the same state, and the same button style always means the same kind of action. All books share one cover shape. |
| **Common region** | Panels with a border hold related items: "Waiting for your reply", "Exchanges in progress", the request form. The saffron left edge marks the region that needs action. |
| **Figure–ground** | Covers have a spine shadow and lift off the page. The confirmation dialog dims the page behind it. Unread notifications sit on a lighter ground with a dot. |
| **Continuity** | The progress line connects the steps of an exchange with a single line that fills in as it advances. The active navigation item is underlined on the same baseline. |
| **Closure** | The step circles and the generated covers read as complete objects from very few marks (a band, a title, a colour). |
| **Uniform connectedness** | The ⇄ icon links the requested and offered books into one swap. |
| **Focal point** | Each page has one green primary button, so the next step is obvious. |
| **Common fate** | Toasts slide in together and leave together. Selecting a condition or offer highlights the whole choice card. |

## Accessibility (quality floor)
- Text contrast meets WCAG AA (4.5:1 for body and hint text, checked for every colour pair).
- Visible saffron focus ring on every interactive element, plus a "Skip to content" link.
- Semantic landmarks, labelled form fields, `aria-current` for navigation and steps, `aria-live` for messages and toasts.
- Works with keyboard only: the account menu, tabs, dialogs, star rating and offer cards.
- Respects "reduce motion". Layouts adapt from 1360px down to 360px wide.
- Mixed Arabic and English text is isolated with `dir="auto"` and `<bdi>`, so names and titles never scramble the reading order.
