# Requirements Document

## 1. Application Overview

### 1.1 Application Name
Foldaway

### 1.2 Application Description
Foldaway is a mobile-first PWA that serves as an emotional letter vault. Users write letters to people, past selves, or unresolved feelings without sending them. Each letter gets sealed and stored privately in a local vault forever or can be permanently burned. Users can also export sealed letters as beautifully formatted PDF files. The app provides a quiet, sacred, and deeply personal space with no accounts, no cloud storage, and no sharing capabilities.

## 2. Users and Usage Scenarios

### 2.1 Target Users
Individuals seeking emotional release through writing unsent letters to process feelings, memories, or unresolved emotions.

### 2.2 Core Usage Scenarios
  - Writing therapeutic letters to people from the past
  - Expressing unspoken feelings to current relationships
  - Processing grief, anger, forgiveness, or love
  - Creating a private emotional archive
  - Releasing emotions by permanently burning letters
  - Exporting sealed letters as keepsake PDF files

## 3. Page Structure and Functionality

### 3.1 Page Structure
```
Foldaway App
├── Landing Page
├── The Clerk (AI Conversation)
├── The Desk (Writing Canvas)
├── The Seal (Sealing Ceremony)
├── The Vault
├── The Burn (Deletion Flow)
└── PDF Export View

Bottom Navigation:
├── Write Tab (→ Landing/Clerk flow)
└── Vault Tab (→ The Vault)
```

### 3.2 Landing Page
**Visual Design:**
  - Full-screen dark background (#1a1208)
  - Centered single folded envelope illustration (SVG)
  - Candlelight flicker effect on envelope
  - Film grain texture overlay

**Content:**
  - Tagline: \"Write it. Seal it. Let it go.\"
  - Subtitle: \"Some things are better left unsent.\"
  - CTA button: \"Write a Letter\"

**Interactions:**
  - Slow fade-in animation on load (1200ms)
  - Tapping \"Write a Letter\" transitions to The Clerk screen

### 3.3 The Clerk (AI Conversation Screen)
**Visual Design:**
  - Dark screen with centered chat bubbles
  - Typewriter cursor blinks before first message
  - AI messages appear with slow typewriter animation
  - Film grain texture overlay

**Conversation Flow:**
  - Questions asked sequentially, one at a time
  - Q1: \"Who is this letter for?\"
  - Q2: \"What's the one thing you needed them to hear?\"
  - Q3: \"Are you writing from hurt, love, anger, or longing?\"
  - Q4: \"How long have you been holding this?\"
  - Final: \"The desk is yours. Take your time.\"

**AI Behavior:**
  - Use MeDo's built-in LLM to power conversation
  - AI responds naturally to each user answer before asking next question
  - Tone: warm, unhurried, non-judgmental
  - User types response and hits Enter to proceed

**Data Storage:**
  - Store all answers in localStorage under current session

**Transition:**
  - After final message: 2 second pause → auto-transition to The Desk

### 3.4 The Desk (Writing Canvas)
**Visual Design:**
  - Full-screen aged cream paper texture background (#f5ead7)
  - Monospace typewriter font (Courier Prime)
  - Top bar: recipient name (from Clerk Q1) in small italic
  - Bottom right: word count in muted color

**Writing Experience:**
  - Raw text only, no formatting toolbar
  - Placeholder text: \"Start wherever feels right...\" (fades in then out)
  - Subtle typewriter click sound on each keystroke

**Actions:**
  - Bottom button: \"I'm done. Seal this.\"
  - Optional floating button (bottom left): \"Need a nudge?\"
    - Triggers AI using Clerk session answers
    - Provides one gentle writing prompt personalized to user's emotional state
    - Uses MeDo's built-in LLM

**Transition:**
  - Tapping \"I'm done. Seal this.\" transitions to The Seal screen

### 3.5 The Seal (Sealing Ceremony)
**Visual Design:**
  - Cream paper background transitions to dark
  - Heading: \"Choose your seal.\"
  - Four large wax seal options in 2x2 grid

**Seal Options:**
  - 🕯️ Grief
  - 🌑 Anger
  - 🌿 Forgiveness
  - ⭐ Love
  - Each seal glows softly on hover/tap

**Input Field:**
  - \"To:\" field pre-filled with recipient name from Clerk Q1

**Sealing Animation:**
  - On seal selection:
    - Wax drip animation (colored wax falls)
    - Stamp press animation with haptic feedback
    - Seal icon embosses onto envelope

**Confirmation:**
  - Button: \"Seal Forever\"
  - On confirm:
    - Paper fold animation (letter folds into envelope)
    - Envelope flap closes and seals
    - Save to localStorage with structure:
      ```
      {
        id: uuid,
        recipient: string,
        sealType: grief|anger|forgiveness|love,
        content: string,
        timestamp: ISO date string,
        clerkAnswers: {
          q1: who it's for,
          q2: what needed to be said,
          q3: emotional tone,
          q4: how long carried
        }
      }
      ```
    - Transition to Vault with success state

### 3.6 The Vault
**Visual Design:**
  - Dark background with warm candlelight ambient feel
  - Film grain texture overlay
  - Grid of sealed envelope cards (2 columns on mobile)

**Envelope Card Display:**
  - Wax seal emoji (large, centered)
  - Recipient name below in serif font
  - Date in small muted text
  - Soft warm glow on hover/focus

**Interactions:**
  - Tap on envelope: shows toast message \"This letter is sealed.\"
  - Swipe left on envelope: reveals action buttons
    - Red \"Burn\" button
    - Blue \"Export\" button

**Empty State:**
  - Centered message: \"Your vault is empty. Some things deserve to be said.\"

**Actions:**
  - Top right: small \"Write a Letter\" icon button

### 3.7 The Burn (Deletion Flow)
**Trigger:**
  - Swipe left on envelope in Vault
  - Tap \"Burn\" button
  - Hold confirmation button for 3 full seconds

**Confirmation Mechanism:**
  - Circular progress ring fills in red while holding
  - Release early: cancels, ring resets

**Burn Animation (on 3 seconds held):**
  - Ember/spark particles burst upward
  - Ash particles drift downward
  - Envelope card fades and crumbles
  - Letter permanently deleted from localStorage

**Completion:**
  - Final message fades in center: \"Gone. And that's okay.\"
  - Message disappears after 3 seconds

### 3.8 PDF Export View
**Trigger:**
  - Swipe left on envelope in Vault
  - Tap blue \"Export\" button

**Export Process:**
  - Generate PDF with following layout:
    - Aged cream paper texture background
    - Top center: chosen wax seal emoji (large)
    - Below seal: \"To: [recipient name]\" in serif font
    - Below recipient: timestamp in format \"Sealed on [Month Day, Year]\"
    - Letter content in Courier Prime font with proper line spacing
    - Bottom right: small watermark \"Foldaway\"
  - Trigger browser download with filename: \"Foldaway_[recipient]_[date].pdf\"

**Confirmation:**
  - Show toast message: \"Letter exported as PDF\"
  - Toast disappears after 2 seconds

### 3.9 Bottom Navigation
**Structure:**
  - Two tabs only
  - ✉️ Write (→ Landing/Clerk flow)
  - 🔒 Vault (→ The Vault)
  - Frosted glass effect on navigation bar

**Constraints:**
  - No top navigation
  - No hamburger menu

## 4. Business Rules and Logic

### 4.1 Data Storage
  - All letter data stored in localStorage only
  - No backend database or cloud storage
  - Vault stored as array under key: \"foldaway_vault\"
  - Each letter contains: id, recipient, sealType, content, timestamp, clerkAnswers

### 4.2 AI Integration
  - Use MeDo's built-in LLM for:
    - The Clerk AI conversation
    - The \"Need a nudge?\" writing prompt feature
  - AI must respond naturally and contextually to user inputs

### 4.3 Privacy Rules
  - No login or signup required
  - No data transmission to servers
  - All data remains on user's device
  - Letters cannot be opened once sealed
  - PDF export happens client-side only

### 4.4 PDF Generation Rules
  - PDF generated entirely in browser using client-side library
  - No server upload or processing
  - PDF includes seal emoji, recipient name, timestamp, and full letter content
  - PDF styling matches app aesthetic with aged paper texture

### 4.5 Sound System
  - Typewriter click sound on each keystroke
  - Subtle seal stamp sound on sealing
  - Ember crackle sound on burn
  - Mute toggle available (top right icon)

### 4.6 Screen Transitions
  - Slow crossfade transitions (800ms ease-in-out)
  - Smooth animations between all screens

## 5. Exception and Boundary Conditions

| Scenario | Handling |
|----------|----------|
| User closes app during Clerk conversation | Session data lost, restart from Landing Page |
| User closes app during writing | Draft not saved, restart from Landing Page |
| localStorage full | Display error message, cannot save new letters |
| User attempts to tap sealed envelope | Show toast: \"This letter is sealed.\" |
| User releases burn button early | Cancel burn action, envelope remains in vault |
| Empty vault state | Display message: \"Your vault is empty. Some things deserve to be said.\" |
| Sound muted | All sound effects disabled, visual feedback only |
| Offline usage | Full functionality available (PWA with service worker) |
| PDF generation fails | Show error toast: \"Export failed. Please try again.\" |
| Browser blocks PDF download | Show instruction toast: \"Please allow downloads to export your letter.\" |

## 6. Acceptance Criteria

  - Landing Page displays with envelope SVG, tagline, subtitle, and CTA button
  - Slow fade-in animation (1200ms) executes on page load
  - Candlelight flicker effect animates on envelope illustration
  - Tapping \"Write a Letter\" transitions to The Clerk screen
  - The Clerk asks 4 questions sequentially with typewriter animation
  - AI responds naturally to user answers using MeDo's built-in LLM
  - After final Clerk message, 2-second pause occurs before auto-transition to The Desk
  - The Desk displays aged cream paper background with typewriter font
  - Typewriter click sound plays on each keystroke
  - Word count displays in bottom right corner
  - \"Need a nudge?\" button triggers personalized AI writing prompt
  - Tapping \"I'm done. Seal this.\" transitions to The Seal screen
  - Four seal options display in 2x2 grid with glow effect on hover/tap
  - Wax drip and stamp press animations execute on seal selection
  - Letter saves to localStorage with correct data structure
  - Paper fold and envelope seal animations execute on confirmation
  - The Vault displays sealed envelopes in 2-column grid
  - Each envelope card shows seal emoji, recipient name, and date
  - Tapping sealed envelope shows toast: \"This letter is sealed.\"
  - Swipe left gesture reveals red \"Burn\" button and blue \"Export\" button
  - Holding burn button for 3 seconds triggers deletion with particle animation
  - Letter permanently deletes from localStorage after burn completion
  - \"Gone. And that's okay.\" message displays and fades after 3 seconds
  - Tapping \"Export\" button generates PDF with correct layout and styling
  - PDF includes seal emoji, recipient name, timestamp, and full letter content
  - PDF downloads with filename format: \"Foldaway_[recipient]_[date].pdf\"
  - Export confirmation toast displays: \"Letter exported as PDF\"
  - Bottom navigation bar displays Write and Vault tabs
  - App functions as mobile-first PWA with 390px width design
  - Desktop view centers 390px app with dark blurred background
  - All tap targets meet 48px minimum height requirement
  - Film grain texture overlay appears on all dark screens
  - Sound mute toggle functions correctly
  - PWA manifest.json configured with correct app metadata
  - Service worker enables offline support
  - App opens immediately without login or signup
  - All data remains in localStorage with no server transmission
  - PDF generation happens entirely client-side without server upload

## 7. Out of Scope for This Release

  - User accounts or authentication system
  - Cloud storage or data synchronization
  - Ability to reopen or edit sealed letters
  - Social sharing features
  - Multi-device synchronization
  - Letter search or filtering capabilities
  - Categories or tags for organizing letters
  - Reminder or notification system
  - Analytics or usage tracking
  - Letter templates or guided prompts beyond AI conversation
  - Customizable seal designs beyond the four provided options
  - Voice-to-text input
  - Collaborative letter writing
  - Letter scheduling or delayed sealing
  - Batch export of multiple letters
  - Custom PDF styling or layout options
  - Email delivery of exported PDFs
