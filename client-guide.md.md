# Client CMS Guide

This guide covers how to use the Huber Law website editor as a **client** user. The editor lets you update the website's content and publish changes to the live site.

---

## Logging In

Open the CMS in your browser or desktop app. You'll be presented with the login screen.

![Login screen](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/login.png)

Enter your **email address** and **password**, then click **Sign In**. If you've forgotten your password, contact your administrator.

---

## The Editor

After logging in you'll land directly in the editor — a split-screen view with the live website on the left and the editing panel on the right.

![Client editor — full view](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/client-editor.png)

### Choosing a page to edit

The **page tabs** across the top (Home, About, Practice Areas, Contact) let you switch between pages. The preview updates to show that page's content.

### Choosing a section to edit

The right panel lists all sections on the current page. Click any section name to open its fields for editing. The live preview will scroll to highlight that section so you can see exactly what you're changing.

---

## Making Changes

Click into any field on the right panel and type your changes. **Changes are saved automatically** — there is no save button to click. A small toast notification appears in the bottom-right corner while a save is in progress, and disappears once saved. If something goes wrong, it will show "Error saving" in red — check your internet connection and try again.

![Editing a section field](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/client-field-edit.png)

The preview on the left updates to reflect your changes as soon as each save completes.

### What you can edit

The sections available to you depend on which page you're on. Here's what each section type contains and what you can change:

**Text sections** — A heading and a body of text. Click the heading or body field and type directly. The body field supports multiple paragraphs — press Enter to start a new line. Use these for your bio, practice descriptions, and any explanatory copy.

**List sections** — A heading followed by a list of items, each with a short title and a description. You can edit the title and description of any item. On some pages you may also be able to add new items or remove existing ones using the **Add item** and **Remove item** buttons.

**Hero sections** — The large banner at the top of a page. Contains a main headline, a supporting line, and a button. Edit any of these to update the page's opening statement.

**CTA sections** — A short call-to-action strip with a headline and a button. Edit the headline text and the button label.

**Contact Form sections** — The heading and intro text above the contact form. The form fields themselves (Name, Email, Message, etc.) are configured separately by an administrator.

> **Tip:** If you're unsure what a field does, make a small test edit and watch the preview on the left — it updates within a second or two so you can see exactly what changed.

---

## Publishing to the Live Website

Saving your changes **does not immediately update the public website.** The public site only updates when you publish.

When you're ready, click the **Publish to Website** button in the top-right corner.

![Publish to Website button](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/client-publish.png)

Publishing triggers a full site rebuild — it takes about 5–10 seconds. The status bar at the bottom confirms when it's done. After publishing, anyone visiting huberlaw.esq will see your updated content.

> **Tip:** You can make several edits across different sections and pages before publishing. There's no need to publish after every individual change.

---

## Changing Your Password

Click the **Account** button in the top-right corner to open the Change Password dialog.

![Account button in header](https://github.com/frostdev-ops/huberlaw-docs/raw/main/images/client-password.png)

Enter your current password, then your new password twice, and confirm. Your new password takes effect immediately.

---

## Logging Out

Click **Log Out** in the top-right corner to end your session.