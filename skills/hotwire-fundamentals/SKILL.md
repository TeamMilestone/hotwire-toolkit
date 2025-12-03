---
name: hotwire-fundamentals
description: This skill should be used when the user asks about "hotwire basics", "what is turbo", "what is stimulus", "hotwire architecture", "turbo drive", "turbo frames", "turbo streams", "stimulus controllers", "how hotwire works", "hotwire getting started", or needs fundamental understanding of the Hotwire framework and its core components.
version: 1.0.0
---

# Hotwire Fundamentals

## Overview

Hotwire (HTML Over The Wire) is a modern approach to building fast, reactive web applications by sending HTML instead of JSON over the wire. It consists of three main components that work together to create rich, interactive experiences without writing much JavaScript.

**Core Philosophy**: Server-rendered HTML + Minimal JavaScript = Fast, maintainable web apps

## The Three Pillars of Hotwire

### 1. Turbo Drive - Speed Up Navigation

**What it does**: Intercepts link clicks and form submissions, making them AJAX requests instead of full page loads.

**How it works**:
```html
<!-- Regular link -->
<a href="/posts">View Posts</a>
<!-- Turbo Drive automatically converts this to AJAX -->
```

**What happens**:
1. User clicks link
2. Turbo Drive intercepts the click
3. Fetches `/posts` via AJAX
4. Replaces `<body>` with new content
5. Updates browser URL
6. No full page reload!

**Benefits**:
- Keeps CSS and JavaScript loaded (faster navigation)
- Smooth transitions between pages
- Preserves scroll position
- Works with existing HTML

**When to use**: Always enabled by default for all links and forms.

**Opt-out if needed**:
```html
<a href="/external" data-turbo="false">External Link</a>
```

---

### 2. Turbo Frames - Partial Page Updates

**What it does**: Updates specific parts of a page without reloading the entire page.

**How it works**:
```html
<!-- Wrap content in a frame -->
<turbo-frame id="comments">
  <h3>Comments</h3>
  <div>...</div>
  <a href="/posts/123/comments/new">Add Comment</a>
</turbo-frame>
```

**What happens**:
1. User clicks "Add Comment" inside frame
2. Turbo fetches `/posts/123/comments/new`
3. Server returns HTML with matching frame:
   ```html
   <turbo-frame id="comments">
     <form>...</form>
   </turbo-frame>
   ```
4. Only the frame content is replaced
5. Rest of page stays intact

**Key Concepts**:

#### Frame IDs Must Match
```html
<!-- Page A -->
<turbo-frame id="user-profile">
  <a href="/users/123">View Profile</a>
</turbo-frame>

<!-- Page B (linked from above) -->
<turbo-frame id="user-profile">
  <!-- This content replaces the frame -->
  <h2>John Doe</h2>
</turbo-frame>
```

#### Lazy Loading
```html
<turbo-frame id="expensive-data" src="/api/data" loading="lazy">
  <p>Loading...</p>
</turbo-frame>
```
- Loads content when scrolled into view
- Perfect for below-the-fold content
- Reduces initial page load time

#### Breaking Out of Frames
```html
<!-- Stay in frame (default) -->
<a href="/edit">Edit</a>

<!-- Navigate entire page -->
<a href="/dashboard" data-turbo-frame="_top">Dashboard</a>

<!-- Target different frame -->
<a href="/details" data-turbo-frame="sidebar">Details</a>
```

**When to use**:
- Forms that update a specific section
- Tabs or navigation within a section
- Lazy-loaded content
- Modal-style interactions
- Pagination within a list

---

### 3. Turbo Streams - Real-time Updates

**What it does**: Updates multiple parts of a page simultaneously, perfect for real-time features.

**How it works**:

#### Server sends Stream actions:
```html
<turbo-stream action="append" target="notifications">
  <template>
    <div class="notification">New message!</div>
  </template>
</turbo-stream>
```

#### Available Actions:
- **append**: Add to end of target
- **prepend**: Add to beginning of target
- **replace**: Replace entire target
- **update**: Replace target's content only
- **remove**: Delete the target
- **before**: Insert before target
- **after**: Insert after target

#### Example: Live Notifications
```ruby
# Rails Controller
def create
  @notification = Notification.create!(notification_params)

  respond_to do |format|
    format.turbo_stream {
      render turbo_stream: turbo_stream.prepend(
        "notifications",
        partial: "notifications/notification",
        locals: { notification: @notification }
      )
    }
  end
end
```

```html
<!-- View -->
<div id="notifications">
  <!-- New notifications will be prepended here -->
</div>
```

#### Real-time with ActionCable/WebSockets
```ruby
# Broadcast from anywhere in your app
Turbo::StreamsChannel.broadcast_append_to(
  "chat_room_#{room.id}",
  target: "messages",
  partial: "messages/message",
  locals: { message: message }
)
```

```html
<!-- Subscribe in view -->
<%= turbo_stream_from "chat_room_#{@room.id}" %>

<div id="messages">
  <!-- Messages appear here in real-time -->
</div>
```

**When to use**:
- Real-time chat or comments
- Live notifications
- Collaborative editing
- Status updates
- Multiple simultaneous updates

---

## Stimulus - JavaScript Sprinkles

**What it is**: Modest JavaScript framework for adding interactivity to HTML.

**Philosophy**: Enhance server-rendered HTML with JavaScript behavior, don't replace it.

### Anatomy of a Stimulus Controller

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  // Define targets (HTML elements to reference)
  static targets = ["name", "output"]

  // Define values (reactive data attributes)
  static values = {
    count: { type: Number, default: 0 }
  }

  // Define classes (CSS class names to apply)
  static classes = ["hidden"]

  // Lifecycle: when controller connects to DOM
  connect() {
    console.log("Controller connected!")
  }

  // Action: triggered by user events
  greet(event) {
    event.preventDefault()
    const name = this.nameTarget.value
    this.outputTarget.textContent = `Hello, ${name}!`
  }

  // Action: increment counter
  increment() {
    this.countValue++
  }

  // Value changed callback
  countValueChanged(value, previousValue) {
    console.log(`Count changed from ${previousValue} to ${value}`)
  }
}
```

### HTML Usage

```html
<div data-controller="greeting">
  <input data-greeting-target="name" type="text">

  <button data-action="click->greeting#greet">
    Greet
  </button>

  <div data-greeting-target="output"></div>

  <button data-action="click->greeting#increment">
    Increment: <span data-greeting-target="count">0</span>
  </button>
</div>
```

### Key Concepts

#### Targets: Reference HTML Elements
```javascript
static targets = ["menu", "button"]

// Access in controller:
this.menuTarget        // First matching element
this.menuTargets       // All matching elements
this.hasMenuTarget     // Boolean check
```

```html
<div data-greeting-target="menu">Menu 1</div>
<div data-greeting-target="menu">Menu 2</div>
```

#### Values: Reactive Data
```javascript
static values = {
  url: String,
  count: Number,
  enabled: Boolean,
  tags: Array,
  settings: Object
}

// Use in controller:
this.urlValue = "https://example.com"
this.countValue++
```

```html
<div data-controller="search"
     data-search-url-value="/api/search"
     data-search-count-value="0">
</div>
```

#### Actions: Event Handling
```html
<!-- Click event (default for buttons) -->
<button data-action="dropdown#toggle">Toggle</button>

<!-- Explicit event -->
<input data-action="keyup->search#query">

<!-- Multiple actions -->
<form data-action="submit->form#validate submit->form#save">

<!-- Action parameters -->
<button data-action="modal#open"
        data-modal-size-param="large"
        data-modal-title-param="Edit Profile">
  Open Modal
</button>
```

```javascript
open(event) {
  const size = event.params.size    // "large"
  const title = event.params.title  // "Edit Profile"
}
```

#### Multiple Controllers
```html
<!-- One element, multiple controllers -->
<div data-controller="dropdown tooltip"
     data-dropdown-open-value="false"
     data-tooltip-text-value="Click to open">
  <button data-action="dropdown#toggle tooltip#show">
    Menu
  </button>
</div>
```

---

## How They Work Together

### Example: Comment System

#### 1. Initial Page Load (Turbo Drive)
```html
<turbo-frame id="comments-section">
  <div id="comments-list">
    <!-- Existing comments -->
  </div>

  <div data-controller="comment-form">
    <form data-action="submit->comment-form#submit">
      <textarea data-comment-form-target="input"></textarea>
      <button type="submit">Post Comment</button>
    </form>
  </div>
</turbo-frame>
```

#### 2. Submit Form (Stimulus + Turbo Frame)
```javascript
// comment_form_controller.js
submit(event) {
  event.preventDefault()

  // Validate (Stimulus)
  if (this.inputTarget.value.trim() === "") {
    alert("Comment cannot be empty")
    return
  }

  // Submit (Turbo Frame handles AJAX)
  event.target.submit()
}
```

#### 3. Server Response (Turbo Stream)
```ruby
# comments_controller.rb
def create
  @comment = Comment.create!(comment_params)

  respond_to do |format|
    format.turbo_stream {
      render turbo_stream: [
        # Add new comment to list
        turbo_stream.prepend("comments-list",
          partial: "comments/comment",
          locals: { comment: @comment }
        ),
        # Reset form
        turbo_stream.replace("comments-section",
          partial: "comments/form"
        )
      ]
    }
  end
end
```

#### 4. Real-time for Other Users (ActionCable)
```ruby
# After create
Turbo::StreamsChannel.broadcast_prepend_to(
  "post_#{@post.id}_comments",
  target: "comments-list",
  partial: "comments/comment",
  locals: { comment: @comment }
)
```

```html
<!-- Other users see it live -->
<%= turbo_stream_from "post_#{@post.id}_comments" %>
```

---

## Mental Model

Think of Hotwire as three layers:

```
┌─────────────────────────────────────────┐
│  Turbo Drive (Global Navigation)       │
│  Automatically speeds up all links      │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Turbo Frames (Partial Updates)        │
│  Surgically update specific sections    │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Turbo Streams (Real-time Updates)     │
│  Multiple updates, broadcasts           │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Stimulus (Interactivity Sprinkles)    │
│  Add JavaScript behavior to HTML        │
└─────────────────────────────────────────┘
```

---

## Decision Tree: When to Use What?

### Need to speed up navigation between pages?
→ **Turbo Drive** (automatic, always on)

### Need to update part of a page?
→ **Turbo Frame**
- Forms that update one section
- Tabs, pagination
- Lazy-loaded content

### Need to update multiple parts simultaneously?
→ **Turbo Streams**
- Adding items to lists
- Real-time notifications
- Multiple concurrent updates

### Need real-time updates from server?
→ **Turbo Streams + ActionCable**
- Chat, comments
- Live dashboards
- Collaborative features

### Need client-side interactivity?
→ **Stimulus**
- Dropdowns, modals
- Form validation
- Toggle visibility
- Any DOM manipulation

---

## Common Patterns

### Pattern 1: Inline Editing
```html
<turbo-frame id="post-<%= post.id %>">
  <%= render "posts/post", post: post %>
</turbo-frame>
```

Click edit → Frame loads edit form → Submit → Frame shows updated post

### Pattern 2: Infinite Scroll
```html
<div id="posts">
  <%= render @posts %>
</div>

<turbo-frame id="pagination" src="<%= posts_path(page: @next_page) %>" loading="lazy">
  Loading more...
</turbo-frame>
```

### Pattern 3: Modal Forms
```html
<turbo-frame id="modal" target="_top">
  <a href="/posts/new">New Post</a>
</turbo-frame>

<!-- Modal displays in frame, success redirects entire page -->
```

### Pattern 4: Live Search
```html
<form data-controller="search" data-action="input->search#query">
  <input type="search" data-search-target="input">
</form>

<turbo-frame id="results">
  <!-- Search results load here -->
</turbo-frame>
```

```javascript
// search_controller.js
query() {
  clearTimeout(this.timeout)
  this.timeout = setTimeout(() => {
    const query = this.inputTarget.value
    Turbo.visit(`/search?q=${query}`, { frame: "results" })
  }, 300)
}
```

---

## Best Practices

1. **Start Simple**: Use Turbo Drive everywhere, add Frames only where needed
2. **Semantic Frame IDs**: Use descriptive names (`user-profile`, not `frame1`)
3. **Lazy Load**: Use `loading="lazy"` for below-the-fold Frames
4. **Error Handling**: Always handle failed requests gracefully
5. **Progressive Enhancement**: Site should work without JavaScript
6. **Keep Stimulus Small**: Controllers should do one thing well
7. **Name Controllers by Purpose**: `dropdown`, `search`, not `utils` or `main`

---

## Debugging Tips

### Turbo Drive Issues
```javascript
// Disable Turbo Drive temporarily
document.addEventListener("turbo:before-fetch-request", (event) => {
  console.log("Fetching:", event.detail.url)
})
```

### Turbo Frame Issues
```javascript
// Log frame navigation
document.addEventListener("turbo:frame-load", (event) => {
  console.log("Frame loaded:", event.target.id)
})

// Frame missing on target page
document.addEventListener("turbo:frame-missing", (event) => {
  console.error("Frame not found:", event.detail.response)
})
```

### Stimulus Issues
```javascript
// Check if controller is connected
connect() {
  console.log("Controller connected:", this.element)
  console.log("Targets found:", this.targets)
}
```

Enable debug mode:
```javascript
// In application.js
window.Stimulus.debug = true
```

---

## Quick Reference Card

| Need | Solution | Syntax |
|------|----------|--------|
| Speed up navigation | Turbo Drive | Automatic |
| Update one section | Turbo Frame | `<turbo-frame id="name">` |
| Update multiple sections | Turbo Streams | `turbo_stream.append(...)` |
| Real-time updates | Streams + Cable | `turbo_stream_from "channel"` |
| Client interactivity | Stimulus | `data-controller="name"` |
| Reference element | Stimulus Targets | `data-name-target="element"` |
| Handle event | Stimulus Actions | `data-action="click->name#method"` |
| Store data | Stimulus Values | `data-name-value="123"` |

---

## Next Steps

- Explore turbo-stimulus skill for advanced patterns
- Check hotwire-native skill for mobile integration
- Use `/hotwire:init` command to set up a new project
- Use `/hotwire:add-frame` to add Frames to existing pages

Hotwire makes building modern web apps feel like magic, but it's just HTML over the wire!
