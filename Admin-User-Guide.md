# Admin CMS Guide

This guide covers the full admin interface of the Huber Law CMS. Admin users have access to all eight tabs: Editor, Dashboard, Pages, Media, Theme, Settings, History, and Users.

---

## Logging In

Open the CMS in your browser or desktop app.

![Login screen](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/login.png)

Enter your admin **email address** and **password**, then click **Sign In**. On success you'll land on the Editor tab.

---

## Navigation

The tab bar across the top provides access to all sections of the CMS. Your logged-in email and a **Log Out** button appear in the top-right corner on every tab.

---

## Editor Tab

The Editor is the primary content editing interface — a split-screen view with the live website preview on the left and the section editor on the right.

![Admin editor — full view](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-editor.png)

### How it works

1. Use the **page tabs** at the top to switch between pages (Home, About, Practice Areas, Contact).
2. The right panel lists all sections on that page. Click a section to open its editor.
3. Edit the fields. **Changes are saved automatically** — there is no save button. A status indicator at the bottom shows: *Unsaved changes → Saving… → All changes saved*.
4. The website preview refreshes after each save so you can see the result immediately.

### Editing a section

Clicking a section opens a type-specific editor on the right. The label at the top confirms which section is active. Changes are saved automatically — no save button.

![Section open for editing](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-section-open.png)

There are seven section types. Each has a distinct purpose and its own set of fields.

---

#### Hero

The full-width banner at the top of a page. Sets the first impression — a bold headline, a supporting line, and a call-to-action button over a solid background.

| Field | Description |
|---|---|
| Heading | The main headline (large, bold) |
| Subheading | A shorter supporting line below the headline |
| CTA text | Label on the call-to-action button |
| CTA link | URL the button points to |
| Background image | Optional image URL to use as the section background |

**Best for:** The top of the Home page. Each page should have at most one Hero.

---

#### Text

A simple heading + body copy block. The body field is a large textarea that accepts multi-paragraph text.

| Field | Description |
|---|---|
| Heading | Section title displayed above the body |
| Body | Main content — can be multiple sentences or paragraphs |

**Best for:** "About" content, practice descriptions, explanatory copy anywhere you need a heading followed by readable prose.

---

#### List

A heading followed by a dynamic list of items, each with its own title and description. Items can be added, removed, and reordered freely.

| Field | Description |
|---|---|
| Heading | Title for the whole list section |
| Items | Each item has a **Title** (short label) and a **Description** (a sentence or two of detail) |

Click **Add item** to append a new entry. Click **Remove item** on any card to delete it.

**Best for:** Practice areas, services offered, key features, FAQs — any content that's naturally a set of named, described things.

---

#### Image-Text

A two-column split layout: text on one side, an image on the other. The image position can be toggled left or right.

| Field | Description |
|---|---|
| Heading | Section title |
| Body | Supporting text (several sentences) |
| Image | URL or media ID of the image (e.g. `/media/portrait.jpg`) |
| Image alt text | Accessibility description of the image (always fill this in) |
| Image position | **Left** or **Right** — which side the image appears on |

**Best for:** Bio sections, "Meet the Attorney" layouts, or any content where a photo and text complement each other.

---

#### CTA

A short, high-contrast band with a single headline and one button. No body text — the point is to prompt action.

| Field | Description |
|---|---|
| Heading | The call-to-action statement |
| Button text | Label on the button |
| Button link | URL the button points to |

**Best for:** Prompts between content sections — "Schedule a Free Consultation", "Contact Us Today", etc.

---

#### Testimonial

A section of client quotes. Multiple testimonials can be added, each with the quote text, the client's name, and their title or context.

| Field | Description |
|---|---|
| Heading | Title for the testimonials section |
| Quotes | Each quote has: **Text** (the quote itself), **Author** (client name), **Title** (their role or context, e.g. "Real Estate Client") |

Click **Add quote** to add a new entry. Click **Remove quote** to delete one.

**Best for:** Social proof on the Home or About page. Works with one quote or several.

---

#### Contact Form

A configurable contact form. You control the heading, the intro text, every field on the form, and the message shown after submission. Field names are generated automatically from labels.

| Field | Description |
|---|---|
| Heading | Title displayed above the form |
| Subheading | Intro text or instructions below the heading |
| Success message | Text shown to the user after they submit the form |
| Form fields | Each field has a **Label**, a **Type** (Text, Email, Phone, Long text), and a **Required** toggle |

Click **Add field** to add a new form field. Click the remove button on a field card to delete it. The HTML `name` attribute for each field is auto-generated from its label — you don't need to set it manually.

**Best for:** The Contact page. There should only be one Contact Form section on the site.

---

### Section animations

Below the content fields is an **Animation** panel. You can assign an animation to control how a section enters the viewport as the user scrolls down.

**Available templates:**

| Template | Effect | Works well with |
|---|---|---|
| `fade-up` | Fades in while rising slightly from below | Hero, Text, CTA, Testimonial |
| `fade` | Fades in with no movement | Text, List, Testimonial |
| `fade-down` | Fades in while dropping slightly from above | Hero, Text, CTA |
| `slide-left` | Enters from the left with a fade | Image-Text, List, CTA |
| `slide-right` | Enters from the right with a fade | Image-Text, List, CTA |
| `slide-up` | Enters from below with more travel than fade-up | List, Image-Text, CTA |
| `zoom-in` | Starts slightly smaller and scales up while fading in | Hero, CTA, Testimonial |
| `lift-in` | Rises with a subtle scale-up | Testimonial, CTA, Image-Text |

You can also set a custom **duration** (milliseconds), **delay** (milliseconds), and **easing** curve for precise control. Click **Clear** to remove the animation from a section entirely.

### Raw JSON editor

Each section has a `{}` button (visible in the Pages tab section list) that opens a raw JSON editor for that section's content. Use this for edge cases the visual editor doesn't cover. Invalid JSON is rejected on save.

---

## Dashboard Tab

![Dashboard](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-dashboard.png)

The Dashboard shows a quick site overview:

- **Site status** — last publish date/time and READY/BUILDING state
- **Quick stats** — total page count, section count, and media file count
- **Publish button** — publishes all current content to the live website (same as the Publish button in the Editor)

---

## Pages Tab

![Pages tab](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-pages.png)

The Pages tab is split into two panels:

**Left — Page list**
- Shows all pages with their URL slug, visibility status, and a drag handle for reordering.
- **Add Page** — creates a new page with a title and slug you specify. New visible pages automatically get a route on the website (`/slug`) and appear in the navigation.
- **Visible toggle** — hides a page from the website without deleting it.
- **Delete** — permanently removes the page and all its sections. The Home page is protected and cannot be deleted or renamed.

**Right — Section list for the selected page**
- Lists every section on the page with Up / Down reorder buttons, a Visible toggle, a `{}` raw JSON button, and a Delete button.
- **Add section** — choose a section type from the dropdown and click Add section. The new section appears at the bottom of the list.
- **Section Content** — below the section list, a full content editor for the selected section (same as in the Editor tab).

---

## Media Tab

![Media library](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-media.png)

The Media tab is the central image library for the site.

- **Upload** — drag and drop image files onto the upload area, or click **Click to browse** to open a file picker. Multiple files can be uploaded at once.
- **Image grid** — all uploaded images appear below the upload area. Click any image to select it and view its details (filename, file size, dimensions, media ID) in the **Media details** panel on the right.
- **Delete** — use the details panel to delete an image. Images referenced by sections cannot be deleted until removed from those sections.

> **Media IDs:** When assigning images to sections, you reference the media ID shown in the details panel (e.g., `/media/logo.jpg`).

---

## Theme Tab

![Theme controls](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-theme.png)

The Theme tab controls the visual design of the website.

| Setting | Description |
|---|---|
| **Primary color** | Main brand color — used for the hero background, headings, and buttons |
| **Accent color** | Secondary brand color — used for accent buttons and highlights |
| **Heading font** | Font for all headings (currently Playfair Display) |
| **Body font** | Font for body text (currently Lato) |
| **Logo URL / media ID** | Path to the logo image (e.g., `/media/logo.jpg`) |

A **Live Preview** at the bottom shows how the selected colors and fonts look together before you save. Click **Save theme** to apply changes.

---

## Settings Tab

![Settings](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-settings.png)

Settings stores global site data used across all pages. Changes save automatically.

**General**
- Site name — the practice name displayed in the browser tab and page titles
- Tagline — short phrase used in SEO and the site header

**Contact**
- Phone, Email, Address, Hours — used in the footer and contact page

**SEO**
- Meta description — shown in Google search results under the site title
- Meta keywords — search engine keyword hints

**Embed**
- Google Maps embed — paste a full Google Maps `<iframe>` embed code to display a map on the contact page

---

## History Tab

![Publish history](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-history.png)

Every time the site is published, a full snapshot of all content is saved. The History tab shows the complete publish log.

| Column | Description |
|---|---|
| ID | Sequential publish number |
| Date | Exact timestamp of the publish |
| Published by | Email/username of who triggered the publish |
| Status | `success` or `failed` |
| Duration | How long the build took |
| Action | **Rollback** button |

**Rollback** restores the website to the exact content of that snapshot — all pages, sections, settings, and theme. The rollback itself creates a new publish entry in the log so it's always auditable.

---

## Users Tab

![Users](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/admin-users.png)

The Users tab manages who can log into the CMS.

The user list shows each user's name, email, role badge (`admin` or `client`), and creation date.

**Add User** — opens a form to create a new user. Set their name, email, password, and role.

**Edit** — modify an existing user's name, email, role, or password.

**Delete** — permanently removes the user account. They will no longer be able to log in.

> **Roles:** `client` users see the simplified editor (this guide's counterpart: `CMS-GUIDE-CLIENT.md`). `admin` users see all eight tabs described in this guide.

---

## Publishing

The **Publish to Website** button appears in the top-right corner of the Editor tab, and also on the Dashboard. Clicking it triggers a full website rebuild using all current CMS content. The build takes approximately 5–10 seconds and the live site at huberlaw.esq updates immediately on completion.

Publishing also saves a snapshot to the History tab for rollback purposes.