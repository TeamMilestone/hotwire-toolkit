---
name: init-turbo
description: Initialize a new Hotwire web project with Turbo and Stimulus
allowed-tools: Write, Bash, Read
---

# Initialize Hotwire Web Project

You are helping the user set up a new Hotwire web project with Turbo and Stimulus.

## Context

- Project type requested: $ARGUMENTS[0] (rails, node, or standalone)
- Current directory: !`pwd`
- Existing package.json or Gemfile: !`ls package.json Gemfile 2>/dev/null || echo "None found"`

## Your Task

Based on the project type, initialize a Hotwire web project:

### For Rails Projects ($ARGUMENTS[0] == "rails"):

1. Check if this is an existing Rails project or new one
2. Add Hotwire gems to Gemfile:
   ```ruby
   gem "turbo-rails"
   gem "stimulus-rails"
   ```
3. Run bundle install
4. Run Rails generators:
   ```bash
   rails turbo:install
   rails stimulus:install
   ```
5. Update application.html.erb to include turbo meta tags
6. Create a simple example page with Turbo Frame

### For Node Projects ($ARGUMENTS[0] == "node"):

1. Check for existing package.json
2. Install Hotwire packages:
   ```bash
   npm install @hotwired/turbo @hotwired/stimulus
   ```
3. Create basic HTML template with Turbo/Stimulus imports
4. Set up Stimulus application
5. Create example controllers directory

### For Standalone HTML ($ARGUMENTS[0] == "standalone"):

1. Create index.html with CDN imports:
   ```html
   <script type="module">
     import * as Turbo from 'https://cdn.skypack.dev/@hotwired/turbo'
     import { Application } from 'https://cdn.skypack.dev/@hotwired/stimulus'
   </script>
   ```
2. Create basic Turbo Frame example
3. Create sample Stimulus controller

## Best Practices

- Always include turbo meta tags for proper navigation
- Set up Stimulus with proper controller conventions
- Include a working example to verify setup
- Add helpful comments in generated code

## After Setup

Explain to the user:
1. What was installed/configured
2. How to run the development server
3. Where to find the example code
4. Next steps for their project
