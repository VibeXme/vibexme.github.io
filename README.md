# Desklasso website

- `Desklasso/` is the website: https://vibexme.github.io/Desklasso/
- `VmaX/*.html` and `Rigloop/*.html` send visitors of the old addresses to the same page there.
- `VmaX/auth/` is where Google sign-in returns in every version of the app. Do not remove it or turn it into a redirect.

Until the app's repository is renamed, its `gh-pages` branch serves `/VmaX/` with the same forwarding pages.
When it is renamed to Desklasso, turn off Pages in that repository: otherwise its forwarding pages would replace `Desklasso/` here and loop.

Never create a new repository called `VmaX`: it would replace these pages and stop the old download links.
