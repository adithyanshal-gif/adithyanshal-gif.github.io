# Task 03 — Put your own page on the internet with GitHub Pages

Goal: Publish your own web page at `<username>.github.io`, made entirely in the GitHub website. By the end of today you have a live link to share.

You will practise:

- Creating a public repository on GitHub

- Writing a complete HTML page with CSS

- Publishing a site with GitHub Pages

- Keeping personal details off a public page

Before you start:

- This page is public: anyone on the internet can read it. Use your first name or a nickname, and never add your phone number or home address.

- You need the HTML and CSS you tried in task 02 (Web pages in one hour: HTML tags and a little CSS). No Git or editor is needed today: you work in the browser.

Steps:

1. On github.com, select + and then New repository. Name it exactly `<username>.github.io`, with your own GitHub username, so GitHub serves it as your site.

2. Choose Public, turn on Add a README, and select Create repository. This repository lives in your own account, not in the course organisation.

3. Select Add file, then Create new file, and name it `index.html`.

4. Write a full page: `<!DOCTYPE html>`, then `<html lang="en">` with a `<head>` that holds `<meta charset="utf-8">` and a `<title>`, and a `<body>`.

5. In the body, add an `<h1>` with your first name or nickname, and a `<p>` on why you are learning to code. Then add a `<ul>` list of three things you want to build.

6. Add an `<a>` link to a site you like. In the head, add a `<style>` block with at least two CSS rules, such as colours and a font.

7. Select Commit changes, write the message `Add my first page`, and commit to `main`.

8. Open Settings, then Pages. Under Build and deployment, choose Deploy from a branch, then branch `main` and folder `/ (root)`, and select Save.

9. Wait one to ten minutes, then open `<username>.github.io` in your browser. Refresh until your page appears.

10. In your course repository on GitHub, open this task's folder. Select Add file, then Create new file, name it `index.html`, paste the same HTML and commit.

11. Create `LINK.md` there the same way, with one line: your page's full address, starting with `https://`. Commit it, then select Submit to AxReview in the portal.

Done when:

- `<username>.github.io` shows your page in a browser

- `index.html` in this task's folder has a head with a title, and a body with a heading, a paragraph, a list and a link

- `index.html` has a `<style>` block with at least two CSS rules

- `LINK.md` holds your page's full address

- The page shows a first name or nickname, and no phone number or home address

Stuck?

- A 404 page usually means the repository name does not match your username exactly, or Pages is still publishing. Wait ten minutes, then check Settings, then Pages.

- Cannot find this task's folder? Open the task in the portal: the drawer shows it under Put this task in.

Learn:

- Quickstart for GitHub Pages (GitHub Docs): https://docs.github.com/en/pages/quickstart

- Creating a GitHub Pages site (GitHub Docs): https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

- Creating new files (GitHub Docs): https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files

Save everything for this task in this task's folder, shown in the task drawer under Put this task in. AxReview reads only the files in that folder.

## What this task asks for

A pass shows a complete HTML page with a little CSS, published from the student's own `<username>.github.io` repository, with the live address recorded in `LINK.md`.

## Files to hand in

- `index.html`
- `LINK.md`

## What AxReview checks

AxReview reads the files you commit in this folder and checks each point below. It does not run your code.

### Needed to pass

- [ ] `index.html` is a complete page with a doctype and `<html>`. Its `<head>` has a `<title>`, and its `<body>` has a heading, a paragraph, a list and at least one link.
- [ ] `LINK.md` contains a live address of the form `https://<username>.github.io`.

### Also checked

- [ ] `index.html` has a `<style>` block with at least two CSS rules, each with a selector, a property and a value.
- [ ] Tags are opened and closed correctly, so the structure of the page is what the student intended.

### Make sure

- AxReview cannot open the live site; the copy of `index.html` and the address in `LINK.md` are the evidence.
- Judge structure, not design: any content, colours and fonts are fine.

### Rules

- The page contains no phone number or home address.
