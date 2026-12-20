# Rigloop website

- `Rigloop/` is the website: https://vibexme.github.io/Rigloop/
- `VmaX/*.html` send visitors of the old address to the same page there.
- `VmaX/auth/` is where Google sign-in returns in every version of the app. Do not remove it or turn it into a redirect.

Until the app's repository is renamed, its `gh-pages` branch serves `/VmaX/` with the same forwarding pages.
When it is renamed to Rigloop, turn off Pages in that repository: otherwise its forwarding pages would replace `Rigloop/` here and loop.

Never create a new repository called `VmaX`: it would replace these pages and stop the old download links.
