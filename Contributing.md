# Contributing

> [한국어](Contributing-ko)

Thank you for your interest in contributing to ivLyrics!

---

## Ways to Contribute

### Bug Reports

Found a bug? Please report it on [GitHub Issues](https://github.com/ivLis-STUDIO/ivLyrics/issues).

Include:
- ivLyrics version
- Spotify version
- Operating system
- Steps to reproduce
- Expected vs actual behavior
- Error messages or screenshots

### Feature Requests

Have an idea? Open an issue with:
- Clear description of the feature
- Use case / problem it solves
- Possible implementation approach (optional)

### Code Contributions

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### Translations

Help translate ivLyrics to more languages:
- See [Internationalization](Internationalization) guide
- Submit translations via pull request

### Documentation

Improve the wiki:
- Fix typos or unclear explanations
- Add examples
- Translate documentation

---

## Development Setup

### Prerequisites

- [Spicetify](https://spicetify.app/) installed
- Compatible Spotify version
- Text editor / IDE

### Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/ivLis-STUDIO/ivLyrics.git
   ```

2. **Link to Spicetify**
   ```bash
   # Windows
   mklink /D "%LocalAppData%\spicetify\CustomApps\ivLyrics" "C:\path\to\ivLyrics"

   # macOS/Linux
   ln -s /path/to/ivLyrics ~/.config/spicetify/CustomApps/ivLyrics
   ```

3. **Apply changes**
   ```bash
   spicetify apply
   ```

4. **Enable dev tools**
   ```bash
   spicetify enable-devtools
   ```

### Development Workflow

1. Make changes to source files
2. Run `spicetify apply` (or use watch mode)
3. Refresh Spotify (Ctrl+Shift+R)
4. Test your changes
5. Check console for errors

---

## Code Style

### JavaScript

- Use `'use strict'`
- Use `const` and `let`, avoid `var`
- Use modern ES6+ features
- Document functions with JSDoc comments

```javascript
/**
 * Description of function
 * @param {string} param - Parameter description
 * @returns {Object} Return value description
 */
function myFunction(param) {
    // Implementation
}
```

### React Components

- Use functional components with hooks
- Use `Spicetify.React`, not imported React
- Clean up effects properly

### CSS

- Prefix all classes with `ivlyrics-`
- Use CSS variables for theming
- Support both light and dark themes

---

## Commit Guidelines

### Format

```
type: short description

Longer description if needed.

Fixes #123
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting, no code change
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

### Examples

```
feat: add support for new AI provider

fix: correct lyrics sync offset calculation

docs: update installation guide for macOS
```

---

## Pull Request Process

1. **Before submitting:**
   - Test your changes thoroughly
   - Update documentation if needed
   - Follow code style guidelines

2. **PR description:**
   - Describe what the PR does
   - Reference related issues
   - Include screenshots for UI changes

3. **Review process:**
   - Maintainers will review your PR
   - Address any feedback
   - PR will be merged when approved

---

## Testing

### Manual Testing

Test these areas when making changes:

- [ ] Lyrics display (all three types)
- [ ] Translation functionality
- [ ] Phonetic notation
- [ ] Fullscreen mode
- [ ] Settings persistence
- [ ] Keyboard shortcuts
- [ ] Different languages

### Browser Console

Check for:
- JavaScript errors
- Network request failures
- Performance issues

---

## Community

- **Discord**: [Join our community](https://discord.gg/2fu36fUzdE)
- **GitHub Issues**: Bug reports and features
- **GitHub Discussions**: Questions and ideas

---

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (LGPL-2.1).

---

## Recognition

Contributors are recognized in:
- GitHub contributors list
- Release notes for significant contributions

Thank you for helping make ivLyrics better!
