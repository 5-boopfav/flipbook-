# Contributing

Thank you for helping improve this HTML/CSS flip-book project.

## Before opening an issue

- Search existing issues first.
- For bugs, include your browser, operating system, screen size, reproduction steps, and console errors if relevant.
- For visual issues, include a screenshot or short recording when possible.
- Do not publish secrets, personal data, private documents, or vulnerability details.

## Pull requests

1. Fork the repository and create a focused branch.
2. Keep changes small and explain the user-facing result.
3. Run the project with `python3 -m http.server 8000` and test the hosted-style experience locally.
4. Test desktop and mobile layouts, portrait and landscape orientation, keyboard navigation, touch interaction, zoom, and page-turn audio.
5. Check that all media paths work and that third-party resources remain available and appropriately licensed.
6. Update `README.md` when setup, behavior, dependencies, or limitations change.

## Code and content standards

- Prefer semantic HTML, readable CSS, and clear vanilla JavaScript.
- Preserve accessibility: meaningful alt text, visible focus states, keyboard support, and descriptive labels.
- Do not commit secrets or unlicensed media.
- Keep the project static and dependency-light unless a change clearly improves the reusable flip-book setup.
- All contributions must comply with the non-commercial license in `LICENSE` and remain open source under the same restriction.

## Security reports

Do not open a public issue for a suspected vulnerability. Follow [SECURITY.md](SECURITY.md) instead.
