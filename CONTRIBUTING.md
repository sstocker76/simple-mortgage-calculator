# Contributing

Thanks for your interest! This is a small project, so the process is light.

1. Open an issue describing the bug or idea, or pick something from [ROADMAP.md](ROADMAP.md).
2. Fork the repository and create a branch.
3. Make your change in `index.html`. Keep it dependency-free and single-file.
4. Check the default scenario still gives the reference figures in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#testing), and test edge cases (0% rate, interest only, payoff disabled, very short and very long terms).
5. Update the documentation and [CHANGELOG.md](CHANGELOG.md) if behaviour changes.
6. Open a pull request.

## Guidelines

- Calculation changes must be explained in [docs/CALCULATIONS.md](docs/CALCULATIONS.md).
- Keep the layout working on mobile.
- Don't add trackers, analytics or external scripts. Everything runs locally.
- Don't add third-party logos or trademarks.
