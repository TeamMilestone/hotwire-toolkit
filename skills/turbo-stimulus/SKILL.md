---
name: turbo-stimulus
description: This skill should be used when the user asks about "advanced turbo patterns", "stimulus composition", "turbo frame pagination", "optimistic UI", "turbo stream templates", "stimulus outlets", "custom turbo stream actions", "debouncing", "form validation with stimulus", "lazy loading strategies", or needs guidance on advanced Turbo Frames, Turbo Streams, and Stimulus controller patterns.
version: 1.0.0
---

# Advanced Turbo & Stimulus Patterns

## Overview

This skill covers advanced patterns, optimization techniques, and best practices for building sophisticated Hotwire applications. Assumes familiarity with Turbo Drive, Frames, Streams, and basic Stimulus.

---

## Advanced Turbo Frame Patterns

### 1. Nested Frames with Proper Scoping

**Problem**: Multiple frames need to update independently.

**Solution**: Use proper frame targeting and nesting.

```html
<turbo-frame id="sidebar">
  <!-- Sidebar navigation -->
  <a href="/users">Users</a>
  <a href="/posts">Posts</a>

  <!-- Nested frame for details -->
  <turbo-frame id="sidebar-details" src="/users/1">
    <p>Loading...</p>
  </turbo-frame>
</turbo-frame>

<turbo-frame id="main-content">
  <!-- Main content loads here -->
</turbo-frame>
```

**Key**: Each frame has its own navigation scope. Links navigate their parent frame unless specified otherwise.

---

### 2. Pagination within Frames

**Pattern**: Infinite scroll or paginated lists without page reload.

```html
<div id="posts-container">
  <turbo-frame id="posts" target="_self">
    <%= render @posts %>

    <% if @next_page %>
      <%= link_to "Load More", posts_path(page: @next_page),
            data: { turbo_frame: "posts" } %>
    <% end %>
  </turbo-frame>
</div>
```

**Server response** (appends to existing):
```ruby
def index
  @posts = Post.page(params[:page])
  @next_page = @posts.next_page

  respond_to do |format|
    if turbo_frame_request?
      format.turbo_stream {
        render turbo_stream: [
          turbo_stream.append("posts-container",
            partial: "posts/post",
            collection: @posts
          ),
          turbo_stream.update("posts",
            partial: "posts/pagination",
            locals: { next_page: @next_page }
          )
        ]
      }
    else
      format.html
    end
  end
end
```

**Alternative**: Lazy loading pagination
```html
<div id="posts-container">
  <%= render @posts %>
</div>

<!-- Automatically loads when scrolled into view -->
<turbo-frame id="next-page" src="<%= posts_path(page: @next_page) %>" loading="lazy">
  <p class="loading">Loading more posts...</p>
</turbo-frame>
```

---

### 3. Modal Dialogs with Frames

**Pattern**: Load modal content in a frame, close returns to previous state.

```html
<!-- Modal container (always present) -->
<turbo-frame id="modal" target="_top">
  <!-- Modal content loads here -->
</turbo-frame>

<!-- Trigger modal -->
<a href="/posts/new" data-turbo-frame="modal">New Post</a>
```

```html
<!-- posts/new.html.erb -->
<turbo-frame id="modal">
  <div class="modal-backdrop">
    <div class="modal">
      <a href="#" data-turbo-frame="modal"
         data-action="click->modal#close">&times;</a>

      <%= form_with model: @post do |f| %>
        <!-- Form fields -->
        <%= f.submit "Create" %>
      <% end %>
    </div>
  </div>
</turbo-frame>
```

**Stimulus controller for close behavior**:
```javascript
// modal_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  close(event) {
    event.preventDefault()
    this.element.innerHTML = "" // Clear modal frame
    this.element.removeAttribute("src")
  }

  // Close on backdrop click
  closeBackdrop(event) {
    if (event.target === event.currentTarget) {
      this.close(event)
    }
  }

  // Close on Escape key
  closeWithKeyboard(event) {
    if (event.key === "Escape") {
      this.close(event)
    }
  }

  connect() {
    this.element.addEventListener("keydown", this.closeWithKeyboard.bind(this))
  }

  disconnect() {
    this.element.removeEventListener("keydown", this.closeWithKeyboard.bind(this))
  }
}
```

---

### 4. Optimistic UI Updates

**Pattern**: Update UI immediately, revert if server fails.

```html
<div data-controller="like" data-like-id-value="<%= post.id %>">
  <button data-action="click->like#toggle"
          data-like-target="button">
    <span data-like-target="icon"><%= liked ? "❤️" : "🤍" %></span>
    <span data-like-target="count"><%= post.likes_count %></span>
  </button>
</div>
```

```javascript
// like_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["button", "icon", "count"]
  static values = { id: Number }

  async toggle(event) {
    event.preventDefault()

    // Save current state for rollback
    const originalIcon = this.iconTarget.textContent
    const originalCount = parseInt(this.countTarget.textContent)

    // Optimistic update
    const isLiked = originalIcon === "🤍"
    this.iconTarget.textContent = isLiked ? "❤️" : "🤍"
    this.countTarget.textContent = isLiked ? originalCount + 1 : originalCount - 1
    this.buttonTarget.disabled = true

    try {
      const response = await fetch(`/posts/${this.idValue}/like`, {
        method: "POST",
        headers: {
          "X-CSRF-Token": this.csrfToken,
          "Accept": "application/json"
        }
      })

      if (!response.ok) throw new Error("Request failed")

      const data = await response.json()
      // Update with server data
      this.countTarget.textContent = data.likes_count

    } catch (error) {
      // Rollback on error
      this.iconTarget.textContent = originalIcon
      this.countTarget.textContent = originalCount
      alert("Failed to update like")
    } finally {
      this.buttonTarget.disabled = false
    }
  }

  get csrfToken() {
    return document.querySelector('meta[name="csrf-token"]')?.content
  }
}
```

---

## Advanced Turbo Streams

### 1. Custom Stream Actions

**Problem**: Need actions beyond append/prepend/replace.

**Solution**: Register custom Turbo Stream actions.

```javascript
// app/javascript/turbo_stream_actions.js
import { StreamActions } from "@hotwired/turbo"

// Custom action: highlight element
StreamActions.highlight = function() {
  this.targetElements.forEach(element => {
    element.classList.add("highlight")
    setTimeout(() => element.classList.remove("highlight"), 2000)
  })
}

// Custom action: scroll to element
StreamActions.scroll_to = function() {
  this.targetElements.forEach(element => {
    element.scrollIntoView({ behavior: "smooth", block: "center" })
  })
}

// Custom action: dispatch event
StreamActions.trigger_event = function() {
  const eventName = this.getAttribute("event-name")
  const eventDetail = JSON.parse(this.getAttribute("event-detail") || "{}")

  this.targetElements.forEach(element => {
    element.dispatchEvent(new CustomEvent(eventName, { detail: eventDetail }))
  })
}
```

**Usage from server**:
```ruby
# Highlight new comment
turbo_stream.action(:highlight, "comment-#{comment.id}")

# Scroll to new item
turbo_stream.action(:scroll_to, "post-#{post.id}")

# Trigger custom event
turbo_stream.action(
  :trigger_event,
  "notification-bell",
  "event-name": "new-notification",
  "event-detail": { count: 5 }.to_json
)
```

---

### 2. Conditional Streams

**Pattern**: Different stream actions based on state.

```ruby
# In controller or model
def broadcast_update
  streams = []

  # Always update the item
  streams << turbo_stream.replace(
    "post-#{id}",
    partial: "posts/post",
    locals: { post: self }
  )

  # If published, add to public feed
  if published?
    streams << turbo_stream.prepend(
      "public-posts",
      partial: "posts/post",
      locals: { post: self }
    )
  end

  # If featured, update featured section
  if featured?
    streams << turbo_stream.update(
      "featured-posts",
      partial: "posts/featured",
      locals: { posts: Post.featured }
    )
  end

  Turbo::StreamsChannel.broadcast_stream_to(
    "posts",
    streams.join
  )
end
```

---

### 3. Batch Updates

**Pattern**: Queue multiple updates, apply all at once.

```javascript
// batch_updater_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = {
    url: String,
    batchSize: { type: Number, default: 5 }
  }

  connect() {
    this.queue = []
    this.timeout = null
  }

  addToQueue(id) {
    this.queue.push(id)

    if (this.queue.length >= this.batchSizeValue) {
      this.flush()
    } else {
      this.scheduleFlush()
    }
  }

  scheduleFlush() {
    clearTimeout(this.timeout)
    this.timeout = setTimeout(() => this.flush(), 1000)
  }

  async flush() {
    if (this.queue.length === 0) return

    const ids = this.queue.splice(0, this.batchSizeValue)

    try {
      await fetch(this.urlValue, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "X-CSRF-Token": this.csrfToken
        },
        body: JSON.stringify({ ids })
      })
    } catch (error) {
      console.error("Batch update failed:", error)
      // Re-queue on failure
      this.queue.unshift(...ids)
    }
  }

  get csrfToken() {
    return document.querySelector('meta[name="csrf-token"]')?.content
  }
}
```

---

## Advanced Stimulus Patterns

### 1. Stimulus Outlets (Controller Composition)

**Pattern**: Controllers communicate with each other.

```javascript
// search_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static outlets = ["results"]

  search(event) {
    const query = event.target.value

    // Call method on results controller
    this.resultsOutlet.updateWith(query)
  }

  // Check if outlet is connected
  resultsOutletConnected(outlet, element) {
    console.log("Results controller connected:", element)
  }
}
```

```javascript
// results_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  async updateWith(query) {
    const response = await fetch(`/search?q=${query}`)
    const html = await response.text()
    this.element.innerHTML = html
  }
}
```

```html
<div data-controller="search"
     data-search-results-outlet="#results">
  <input type="search" data-action="input->search#search">
</div>

<div id="results" data-controller="results">
  <!-- Search results here -->
</div>
```

---

### 2. Debouncing & Throttling

**Pattern**: Limit how often actions fire.

```javascript
// debounce_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = {
    delay: { type: Number, default: 300 }
  }

  connect() {
    this.timeout = null
  }

  // Debounce: Wait until user stops typing
  debounce(event) {
    clearTimeout(this.timeout)

    this.timeout = setTimeout(() => {
      this.fire(event)
    }, this.delayValue)
  }

  fire(event) {
    // Your actual logic here
    console.log("Debounced:", event.target.value)
  }

  disconnect() {
    clearTimeout(this.timeout)
  }
}
```

```html
<input data-controller="debounce"
       data-action="input->debounce#debounce"
       data-debounce-delay-value="500">
```

**Throttling** (fire at most once per interval):
```javascript
throttle(event) {
  if (this.throttling) return

  this.throttling = true
  this.fire(event)

  setTimeout(() => {
    this.throttling = false
  }, this.delayValue)
}
```

---

### 3. Form Validation Pattern

**Pattern**: Validate fields before submission.

```javascript
// form_validator_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["field", "error", "submit"]

  validate(event) {
    const field = event.target
    const errorElement = this.errorTargets.find(
      el => el.dataset.field === field.name
    )

    const errors = this.validateField(field)

    if (errors.length > 0) {
      this.showErrors(field, errorElement, errors)
    } else {
      this.clearErrors(field, errorElement)
    }

    this.updateSubmitButton()
  }

  validateField(field) {
    const errors = []

    // Required check
    if (field.required && !field.value.trim()) {
      errors.push("This field is required")
    }

    // Email validation
    if (field.type === "email" && field.value) {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      if (!emailRegex.test(field.value)) {
        errors.push("Invalid email format")
      }
    }

    // Min length
    const minLength = field.getAttribute("data-min-length")
    if (minLength && field.value.length < parseInt(minLength)) {
      errors.push(`Minimum ${minLength} characters required`)
    }

    // Custom validation
    if (field.hasAttribute("data-validate")) {
      const customRule = field.getAttribute("data-validate")
      // Add custom validation logic
    }

    return errors
  }

  showErrors(field, errorElement, errors) {
    field.classList.add("error")
    field.setAttribute("aria-invalid", "true")

    if (errorElement) {
      errorElement.textContent = errors.join(", ")
      errorElement.hidden = false
    }
  }

  clearErrors(field, errorElement) {
    field.classList.remove("error")
    field.removeAttribute("aria-invalid")

    if (errorElement) {
      errorElement.textContent = ""
      errorElement.hidden = true
    }
  }

  updateSubmitButton() {
    const hasErrors = this.fieldTargets.some(
      field => field.classList.contains("error") || !field.validity.valid
    )

    if (this.hasSubmitTarget) {
      this.submitTarget.disabled = hasErrors
    }
  }

  submitForm(event) {
    // Validate all fields before submit
    let hasErrors = false

    this.fieldTargets.forEach(field => {
      const errors = this.validateField(field)
      if (errors.length > 0) {
        hasErrors = true
        const errorElement = this.errorTargets.find(
          el => el.dataset.field === field.name
        )
        this.showErrors(field, errorElement, errors)
      }
    })

    if (hasErrors) {
      event.preventDefault()
      // Scroll to first error
      const firstError = this.element.querySelector(".error")
      firstError?.scrollIntoView({ behavior: "smooth", block: "center" })
    }
  }
}
```

```html
<form data-controller="form-validator"
      data-action="submit->form-validator#submitForm">

  <div>
    <input type="email"
           name="email"
           required
           data-form-validator-target="field"
           data-action="blur->form-validator#validate">
    <span data-form-validator-target="error"
          data-field="email"
          hidden
          class="error-message"></span>
  </div>

  <div>
    <input type="password"
           name="password"
           required
           data-min-length="8"
           data-form-validator-target="field"
           data-action="blur->form-validator#validate">
    <span data-form-validator-target="error"
          data-field="password"
          hidden
          class="error-message"></span>
  </div>

  <button type="submit" data-form-validator-target="submit">
    Submit
  </button>
</form>
```

---

### 4. Reusable Mixins Pattern

**Pattern**: Share behavior across controllers using inheritance or composition.

```javascript
// mixins/refreshable.js
export const Refreshable = (Base = Controller) => class extends Base {
  static values = {
    ...Base.values,
    refreshInterval: { type: Number, default: 5000 },
    refreshUrl: String
  }

  connect() {
    super.connect()
    this.startRefreshing()
  }

  disconnect() {
    super.disconnect()
    this.stopRefreshing()
  }

  startRefreshing() {
    this.refreshTimer = setInterval(() => {
      this.refresh()
    }, this.refreshIntervalValue)
  }

  stopRefreshing() {
    clearInterval(this.refreshTimer)
  }

  async refresh() {
    if (!this.refreshUrlValue) return

    const response = await fetch(this.refreshUrlValue)
    const html = await response.text()
    this.element.innerHTML = html
  }
}
```

**Usage**:
```javascript
// dashboard_controller.js
import { Controller } from "@hotwired/stimulus"
import { Refreshable } from "../mixins/refreshable"

export default class extends Refreshable(Controller) {
  // Inherits refresh functionality

  customMethod() {
    // Your custom logic
  }
}
```

```html
<div data-controller="dashboard"
     data-dashboard-refresh-url-value="/dashboard/stats"
     data-dashboard-refresh-interval-value="10000">
  <!-- Auto-refreshes every 10 seconds -->
</div>
```

---

## Performance Optimization

### 1. Lazy Frame Loading Strategy

```html
<!-- Critical content: Load immediately -->
<turbo-frame id="hero">
  <%= render "hero" %>
</turbo-frame>

<!-- Above fold: Load immediately -->
<turbo-frame id="featured-posts">
  <%= render "featured" %>
</turbo-frame>

<!-- Below fold: Lazy load -->
<turbo-frame id="recommendations" src="/recommendations" loading="lazy">
  <div class="skeleton">Loading recommendations...</div>
</turbo-frame>

<!-- Far below: Lazy load -->
<turbo-frame id="archive" src="/archive" loading="lazy">
  <div class="skeleton">Loading archive...</div>
</turbo-frame>
```

### 2. Cache Frame Responses

```ruby
# Controller
def show
  @post = Post.find(params[:id])

  fresh_when(@post, public: turbo_frame_request?)
end

# View
<% cache @post do %>
  <turbo-frame id="post-<%= @post.id %>">
    <%= render @post %>
  </turbo-frame>
<% end %>
```

### 3. Prefetch Frames

```html
<!-- Prefetch likely navigation targets -->
<a href="/posts/123"
   data-turbo-prefetch="true">
  View Post
</a>

<!-- Frame will start loading on hover -->
<turbo-frame id="modal"
             data-turbo-prefetch="true">
</turbo-frame>
```

---

## Common Pitfalls & Solutions

### 1. Frame Not Found

**Problem**: Target page doesn't have matching frame.

**Solution**: Return partial with frame, or use `turbo_frame_request?`

```ruby
def show
  @post = Post.find(params[:id])

  if turbo_frame_request?
    render partial: "posts/post_frame", locals: { post: @post }
  else
    render :show
  end
end
```

### 2. Form Redirects Outside Frame

**Problem**: Successful form submit navigates entire page.

**Solution**: Use `data-turbo-frame="_top"` for full navigation, or return Turbo Stream.

```ruby
def create
  @post = Post.create(post_params)

  respond_to do |format|
    format.turbo_stream {
      render turbo_stream: turbo_stream.replace("post-form", @post)
    }
    format.html { redirect_to @post }
  end
end
```

### 3. Stimulus Controller Not Connecting

**Check**:
- Controller is registered in `application.js`
- Data attribute matches: `data-controller="my-thing"` → `my_thing_controller.js`
- Enable debug: `Stimulus.debug = true`

---

## Best Practices Summary

1. **Frame Scoping**: Keep frames focused on single concerns
2. **Lazy Loading**: Defer non-critical content
3. **Optimistic UI**: Update immediately, rollback on error
4. **Stimulus Composition**: Use outlets for controller communication
5. **Debounce**: Always debounce search/filter inputs
6. **Cache**: Cache frame responses when possible
7. **Error Handling**: Always handle failed requests gracefully
8. **Accessibility**: Maintain ARIA attributes, keyboard navigation
9. **Progressive Enhancement**: Site works without JavaScript
10. **Small Controllers**: One controller per behavior, compose them

---

## Next Steps

- Check hotwire-native skill for mobile integration patterns
- Use `/hotwire:analyze` to find optimization opportunities
- Explore real-time features with ActionCable integration

Master these patterns to build truly sophisticated Hotwire applications!
