---
name: add-frame
description: Add a Turbo Frame to an existing page with lazy loading or eager loading
allowed-tools: Read, Edit, Write
---

# Add Turbo Frame to Page

You are helping the user add a Turbo Frame to their HTML page for partial page updates.

## Context

- Target file: $ARGUMENTS[0] (the HTML/ERB/template file to modify)
- Frame name: $ARGUMENTS[1] (unique identifier for the frame)
- Loading type: $ARGUMENTS[2] (lazy, eager, or manual - defaults to eager)
- Source URL: $ARGUMENTS[3] (optional - URL to load content from)

## Your Task

1. **Read the target file** to understand its structure

2. **Add Turbo Frame** based on loading type:

   ### Eager Loading (default):
   ```html
   <turbo-frame id="frame-name">
     <!-- Existing content that can be replaced -->
     <div>
       <h2>Current Content</h2>
       <!-- Frame content here -->
     </div>
   </turbo-frame>
   ```

   ### Lazy Loading (loads on visible):
   ```html
   <turbo-frame id="frame-name" src="/path/to/content" loading="lazy">
     <p>Loading...</p>
   </turbo-frame>
   ```

   ### Manual Loading:
   ```html
   <turbo-frame id="frame-name">
     <div>
       <p>Click below to load</p>
       <a href="/path/to/content">Load Content</a>
     </div>
   </turbo-frame>
   ```

3. **Ensure target attribute if needed**:
   - `target="_top"` - Break out of frame, navigate entire page
   - `target="another-frame"` - Target different frame

4. **Add corresponding server endpoint** (if lazy loading):
   - Rails: Show controller action responding with frame
   - Node: Show route handler
   - Explain the response should include matching turbo-frame tag

## Best Practices

- Use semantic, descriptive frame IDs (e.g., "comments-list", "user-profile")
- Include loading state for better UX (lazy frames)
- Wrap related content that updates together
- Avoid nesting frames deeply (keep it simple)

## Example Patterns

### Comments Section (Lazy):
```html
<turbo-frame id="comments-list" src="/posts/123/comments" loading="lazy">
  <p>Loading comments...</p>
</turbo-frame>
```

### Edit Form (Modal-style):
```html
<turbo-frame id="post-editor" target="_top">
  <a href="/posts/123/edit">Edit Post</a>
</turbo-frame>
```

### Inline Update:
```html
<turbo-frame id="post-stats">
  <div>
    <span>❤️ 42 likes</span>
    <span>💬 12 comments</span>
  </div>
</turbo-frame>
```

## After Adding Frame

Explain to the user:
1. What the frame does
2. How to update it from the server
3. How to link/form to it from other parts of the page
4. Common gotchas (matching IDs, src paths)
