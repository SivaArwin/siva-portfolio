# Siva Krishnamurthi: portfolio

A one-page portfolio with seven product case studies. It is a static site, so there is no build step.

- `public/index.html`: the page
- `public/pip.jpg`, `public/siva-suit.jpg`: the pictures
- `firebase.json`: Firebase Hosting settings
- `.firebaserc`: the Firebase project this folder deploys to

This site has its own GitHub repository and its own Firebase project. Do not deploy it to `pip-s-stall`: that would replace the Pip's PM Stand site.

## 1. Put it on GitHub

Create an empty repository named `siva-portfolio` at https://github.com/new (no README, no .gitignore). Then, inside this folder:

```powershell
git init
git add .
git commit -m "Portfolio: first version"
git branch -M main
git remote add origin https://github.com/SivaArwin/siva-portfolio.git
git push -u origin main
```

## 2. Put it on Firebase

```powershell
firebase login
firebase projects:create siva-krishnamurthi-portfolio --display-name "Siva Portfolio"
firebase deploy --only hosting
```

The site goes live at https://siva-krishnamurthi-portfolio.web.app

- **Project ID already taken?** Choose another ID, use it in the create command, and change it in `.firebaserc` before you deploy.
- **Deploy says there is no Hosting site?** Open the project at https://console.firebase.google.com, choose Hosting, click Get started, then deploy again.

## 3. Update the live site from GitHub

```powershell
firebase init hosting:github
```

- Repository: `SivaArwin/siva-portfolio`
- Run a build script before every deploy: **No**
- Deploy to the live channel when a PR is merged: **Yes**
- Live channel branch: `main`

Then save the files it creates:

```powershell
git add .
git commit -m "Deploy from GitHub"
git push
```

After this, every push to `main` updates the live site.
