# Conversation Experience Design Slideshow

## Overview
An animated web-based slideshow showcasing conversation design principles with realistic chat scripts. Features a split-screen layout with context on the left and conversations on the right.

## Design Specifications

### Brand Colors
- **Background**: #1B1B1B (dark charcoal)
- **Text**: #FFFFFF (white) / #CCCCCC (light gray)
- **Good**: #FF6B35 (orange)
- **Great**: #7B68EE (purple)
- **Exceptional**: #00CED1 (teal)
- **Chat bubbles** (iMessage style):
  - Agent: #3A3A3C (dark gray)
  - User: #007AFF (Apple blue)

### Layout

**Title Slides**: Centered, full-screen question

**Script Slides**: Split-screen layout
- **Left panel (35%)**: Progressive context panel showing:
  - All past titles and principles (grayed out at 50% opacity)
  - Current principle highlighted with full principle label (e.g., "A good conversation" + "is inviting")
  - Principles include both the category label and the specific trait
- **Right panel (65%)**: Chat conversation with multiple interactions

### Slide Structure

| Slide | Content | Duration |
|-------|---------|----------|
| 1 | Title: "What's a **good** conversation?" | 3s |
| 2 | Good: "is inviting" + AEP access conversation | 12s |
| 3 | Good: "completes tasks" + Furniture delivery conversation | 12s |
| 4 | Title: "What's a **great** conversation?" | 3s |
| 5 | Great: "disambiguates" + Revenue query conversation | 14s |
| 6 | Great: "handles errors gracefully" + Journey creation conversation | 14s |
| 7 | Title: "What's an **exceptional** conversation?" | 3s |
| 8 | Exceptional: "anticipates needs" + Flight rebooking conversation | 14s |
| 9 | Exceptional: "is personalized" + Font recommendation conversation | 14s |
| 10 | End: Adobe logo + cycling "good → great → exceptional" | 6s |

### Conversation Scripts

Each script includes multiple back-and-forth interactions to feel complete:
- Agent greeting/response
- User request
- Agent action/clarification
- User follow-up
- Agent completion

### Animation Effects

- **Slide transitions**: Smooth fade (0.3s)
- **Chat bubbles**: Slide in from left (agent) or right (user)
- **Streaming text**: Words appear sequentially (80ms per word)
- **End slide**: Words cycle through good → great → exceptional (1.2s each)
- **Progress bar**: Gradient from orange → purple → teal

### Icons
- **User**: Realistic profile icon with face (eyes, nose, smile) on orange gradient circle background
- **Agent**: AI sparkle/star icon on purple gradient circle background (representing AI assistant)

### Technical Implementation

**Single HTML File Structure:**
```
index.html
├── <style> - All CSS including animations
├── <div class="slideshow">
│   ├── Title slides (centered)
│   ├── Script slides (split-layout with context-panel + chat-panel)
│   └── End slide
└── <script> - Timing, streaming text, chat animations
```

**Key Features:**
- Responsive design (stacks vertically on mobile)
- Progressive context panel accumulates all past principles (grayed) while highlighting current
- Full principle labels shown (e.g., "A good conversation" + "is inviting")
- Progress bar showing slideshow position
- Keyboard navigation (arrow keys)
- Auto-play with pause on hover
- Streaming text effect for chat messages (80ms per word)

## Files
- `index.html` - Single self-contained slideshow file
- `SPEC.md` - This specification document

## Verification
1. Open `index.html` in browser
2. Verify split-screen layout with context on left
3. Check that conversations have multiple interactions
4. Verify streaming text effect on messages (80ms per word)
5. Confirm progressive context panel shows past principles grayed and current highlighted
6. Verify full principle labels displayed (e.g., "A good conversation" + "is inviting")
7. Check AI sparkle icon for agent and realistic profile icon for user
8. Confirm end slide cycles through good → great → exceptional
9. Test responsive layout on mobile

## Hosting
- Can be deployed to GitHub Pages, Netlify, or any static hosting
- Single file makes deployment simple - just upload `index.html`
