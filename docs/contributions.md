# Contribution Guidelines

Thank you for your interest in contributing to XLQDA.

This project's main repository is located on GitHub at:
https://github.com/kw83/XLQDA

---

## Getting Started

- **Fork the repository** on GitHub.
- **Clone your fork** to your local machine:

    ```bash
    git clone [https://github.com/](https://github.com/)<your-username>/XLQDA.git
    ```

    (Replace `<your-username>` with your GitHub username.)
- **Add the upstream repository** to keep your fork up-to-date:

    ```bash
    git remote add upstream [https://github.com/kw83/XLQDA.git](https://github.com/kw83/XLQDA.git)
    ```

- **Create a new branch** for your contribution:

    ```bash
    git checkout -b feature/your-feature-name
    ```

    or for bug fixes:

    ```bash
    git checkout -b bugfix/your-bug-fix-name
    ```

---

## Making Changes

- **Follow the project's coding style and conventions.** Refer to existing code for guidance.
- **Write clear and concise commit messages.** Use the present tense ("Add feature" not "Added feature").
- **Include relevant tests** for your changes. New features should have accompanying unit tests to ensure functionality and prevent regressions. Bug fixes should include tests that specifically target the fixed issue.
- **Document your changes** if they introduce new functionality or modify existing behavior. Update any relevant documentation files (e.g., README, configuration files).
- **Keep your changes focused** on a single issue or feature. If you have multiple unrelated changes, please submit them as separate pull requests.
- **Regularly rebase your branch** onto the `main` branch to avoid merge conflicts:

    ```bash
    git fetch upstream
    git rebase upstream/main
    ```

---

## Submitting a Pull Request

- **Push your changes** to your fork on GitHub:

    ```bash
    git push origin your-branch-name
    ```
- **Create a pull request** through the GitHub website for your fork targeting the `main` branch of `kw83/XLQDA`.
- **Provide a clear and descriptive title and summary** of your changes. Explain the problem you are solving or the feature you are adding.
- **Reference any related issues** in your pull request description (e.g., "Fixes #123").
- **Be responsive to feedback** on your pull request. We may ask for changes or clarifications.
- **Once your pull request is approved**, it will be merged into the `main` branch.