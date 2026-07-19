# Contributing

Thanks for considering a contribution to the Grandmir landing page project.

## Workflow

1. Fork the repository and create a feature branch:
   ```bash
   git checkout -b feature/my-change
   ```
2. Make your changes. Keep to the existing code style (see `.editorconfig`).
3. If you touched CSS or JS/HTML formatting, run:
   ```bash
   npm run format
   npm run lint:css
   ```
4. Test the page locally with `npm start` and check both desktop and mobile breakpoints.
5. Commit with a clear message and open a pull request describing the change.

## Code Style

- 2-space indentation (enforced via `.editorconfig`)
- CSS custom properties live in `:root` at the top of `css/styles.css` — reuse existing tokens rather than hardcoding new colors
- Keep JavaScript framework-free and dependency-light unless there's a strong reason otherwise
- Prefer semantic HTML elements over generic `<div>`s where possible

## Reporting Issues

Please include:
- Browser/OS and viewport size
- Steps to reproduce
- Expected vs. actual behavior
- Screenshots if the issue is visual
