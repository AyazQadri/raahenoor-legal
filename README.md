# raahenoor-legal

Public legal pages for **Raah-e-Noor: Quran & Namaz** (Android, `com.stormware.raahenoor`) by
Stormware Technologies. Plain static HTML + one CSS file, no scripts, served by GitHub Pages.

| File | Purpose |
|---|---|
| `index.html` | Privacy policy (Play Console "Privacy policy" URL) |
| `delete-account.html` | Account and data deletion (Play Console "Delete account URL") |
| `terms.html` | Terms of service |
| `style.css` | Shared styles (green `#0B5D3B` / gold `#C9A227`, light and dark mode) |

Keep these pages in sync with the in-app copies in
`src/screens/privacyPolicyScreen/constants.ts` and `src/screens/termsOfServiceScreen/constants.ts`
and change the "Last updated" date whenever data handling changes.

## Publish with GitHub Pages (one time)

Prerequisites: `gh` installed and logged in (`gh auth status`).

```bash
# 1. Copy this folder somewhere outside the app repo and make it its own git repo
cp -R legal-site ~/raahenoor-legal
cd ~/raahenoor-legal
git init -b main
git add .
git commit -m "Raah-e-Noor legal pages"

# 2. Create the public repo and push
gh repo create raahenoor-legal --public --source=. --remote=origin --push

# 3. Turn on GitHub Pages from the main branch, root folder
OWNER=$(gh api user -q .login)
gh api -X POST "repos/$OWNER/raahenoor-legal/pages" -f "source[branch]=main" -f "source[path]=/"

# 4. Check the build (status becomes "built" after a minute or two)
gh api "repos/$OWNER/raahenoor-legal/pages" -q '.status + "  " + .html_url'
```

## Resulting URLs

Replace `ayazqadri` with your GitHub username (`gh api user -q .login`):

- Privacy policy: `https://ayazqadri.github.io/raahenoor-legal/`
- Delete account: `https://ayazqadri.github.io/raahenoor-legal/delete-account.html`
- Terms: `https://ayazqadri.github.io/raahenoor-legal/terms.html`

Use these in Play Console (App content → Privacy policy, Data safety → Delete account URL) and in
the app's constants.

## Updating later

```bash
cd ~/raahenoor-legal
# edit the files, then:
git commit -am "Update privacy policy" && git push
```

GitHub Pages redeploys automatically on every push to `main`.
