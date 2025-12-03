# Version History

## [1.0.0] - 2025-01-04

### Initial Release

A comprehensive Claude Code plugin for Hotwire and Hotwire Native development.

#### Commands
- **`/hotwire:init-turbo [rails|node|standalone]`** - Initialize Hotwire web projects
- **`/hotwire:init-native [ios|android|both]`** - Set up Hotwire Native mobile apps
- **`/hotwire:add-frame [file] [name] [type]`** - Add Turbo Frames to existing pages
- **`/hotwire:create-bridge [name] [platform]`** - Generate Bridge Components for web-native communication

#### Agents
- **`turbo-analyzer`** - Analyzes codebases for Turbo optimization opportunities
  - Identifies full page reloads that should use Frames
  - Suggests Turbo Streams for real-time features
  - Finds Stimulus controller extraction opportunities
  - Provides prioritized optimization reports

- **`native-converter`** - Helps convert web features to native implementations
  - Identifies features that benefit from native capabilities
  - Generates complete Bridge Component code (web + iOS + Android)
  - Provides platform-specific setup instructions
  - Includes testing and debugging guidance

#### Skills
- **`hotwire-fundamentals`** (~4,000 words) - Core Hotwire concepts
  - Turbo Drive, Frames, and Streams fundamentals
  - Stimulus controllers, targets, values, and actions
  - How components work together
  - Decision tree for choosing the right tool
  - Common patterns and best practices

- **`turbo-stimulus`** (~5,000 words) - Advanced patterns
  - Nested frames and pagination
  - Modal dialogs and optimistic UI
  - Custom Turbo Stream actions
  - Stimulus outlets and composition
  - Debouncing, throttling, and form validation
  - Performance optimization strategies

- **`hotwire-native`** (~6,500 words) - Mobile development
  - Hotwire Native architecture overview
  - Path Configuration for URL routing
  - Bridge Components for native features
  - Native Screens for performance-critical UI
  - Complete iOS setup guide (Swift, Xcode)
  - Complete Android setup guide (Kotlin, Android Studio)
  - Common bridge component patterns
  - Testing and debugging strategies

#### Documentation
- Comprehensive README with installation and usage guides
- Architecture documentation explaining design decisions
- Development guide for contributors
- Complete examples and troubleshooting

#### Key Features
- **Integrated approach**: Single plugin for web and mobile development
- **Progressive enhancement**: Web-first with mobile enhancements
- **Auto-loading skills**: Knowledge injected based on user questions
- **Complete code generation**: Ready-to-use implementations
- **Cross-platform support**: iOS and Android with shared web codebase

### Technical Details

**Plugin Structure**:
- 4 commands for common tasks
- 2 specialized agents for analysis
- 3 comprehensive skills totaling ~15,500 words
- Full documentation suite

**Compatibility**:
- Claude Code: Latest version
- Hotwire: All versions (Turbo, Stimulus)
- Hotwire Native iOS: 1.2.2+
- Hotwire Native Android: 1.2.4+

**Dependencies**:
- None (pure Claude Code plugin)

### Installation

```bash
# From GitHub
/plugin install github:teammilestone/hotwire-toolkit

# From marketplace (when available)
/plugin marketplace add anthropics/claude-code
/plugin install hotwire-toolkit
```

### Credits

Built for the Hotwire community to make web-first mobile development accessible to everyone.

### License

MIT License - See LICENSE file for details.

---

## Upcoming Features

Planned for future releases:

### v1.1.0 (Planned)
- [ ] `/hotwire:add-stream` command for Turbo Streams
- [ ] `/hotwire:stimulus` command for controller generation
- [ ] Expanded examples in skills/references directories
- [ ] More bridge component templates

### v1.2.0 (Planned)
- [ ] `hotwire-testing` skill for testing strategies
- [ ] `hotwire-deployment` skill for deployment guides
- [ ] Performance analysis tools
- [ ] Migration guides for legacy apps

### v2.0.0 (Future)
- [ ] MCP integration for external services
- [ ] Template system for common patterns
- [ ] Interactive tutorials
- [ ] Project scaffolding system

---

## Contributing

We welcome contributions! See [DEVELOPMENT.md](DEVELOPMENT.md) for guidelines.

### How to Contribute

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a Pull Request

### Areas for Contribution

- New commands for common tasks
- Additional agents for specialized analysis
- Expanded skills with more examples
- Documentation improvements
- Bug fixes and optimizations
- Bridge component templates
- Example projects

---

## Support

- **Issues**: [GitHub Issues](https://github.com/teammilestone/hotwire-toolkit/issues)
- **Discussions**: [GitHub Discussions](https://github.com/teammilestone/hotwire-toolkit/discussions)
- **Hotwire Community**: [Discord](https://discord.gg/hotwire)

---

## Acknowledgments

Special thanks to:
- The Hotwire team for creating an amazing framework
- The Claude Code team for the plugin system
- The Hotwire community for inspiration and feedback
