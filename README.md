# Rehan Butt — Personal Portfolio

A responsive, dark-themed personal portfolio built with plain HTML, CSS and JavaScript. It is ready to edit in VS Code and publish using GitHub Pages.

## 1. Before publishing — personalize it

Open `index.html` in VS Code and update:

- **Semester:** Find `Update your semester` and replace it with your current semester.
- **Email:** Already set to `brehan984@gmail.com`.
- **GitHub:** Already linked to `https://github.com/brehan984-prog`.
- **LinkedIn:** Already linked to `https://www.linkedin.com/in/rehan-butt-52a706452/`.
- **Password Checker:** Linked to `https://github.com/brehan984-prog/PasswordChecker`. Replace the other sample project descriptions with your actual completed labs before submission.
- **Skills:** Keep only the skills you can actually use.
- **Photo:** The initials avatar (RB) is a placeholder. You can keep it or replace it with a photo you have permission to publish.

The semester, email, profile links and project details are intentionally left editable rather than guessed.

## 2. Preview locally

1. Open this folder in VS Code.
2. Open `index.html` in a browser (or use the Live Server extension).
3. Test the navigation, links and layout at desktop and mobile widths.

## 3. Push to GitHub

Create a **public** repository named exactly:

`brehan984-prog.github.io`

Then open the terminal in this folder and run:

```bash
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/brehan984-prog/brehan984-prog.github.io.git
git push -u origin main
```

The commands above are filled in with your GitHub username. If Git says the remote already exists, use `git remote set-url origin https://github.com/USERNAME/USERNAME.github.io.git`.

## 4. Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then click **Save**.
5. Wait for the deployment and visit `https://brehan984-prog.github.io`.

## Notes for the assignment

- Keep this README and the included `LICENSE` file in your repository.
- This is an original starter design created for this portfolio, not a downloaded third-party theme.
- Take the screenshots required by your assignment: repository, Copilot prompts, Pages settings/deployment and live website. Ensure screenshots show the date/time and your username where possible.
- Do not publish your phone number, home address, CMS ID or other sensitive information.
