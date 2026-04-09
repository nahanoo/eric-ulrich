# Academic Jekyll Site Starter

A simple GitHub Pages-ready academic website built with Jekyll.

It includes:
- a homepage
- research/projects page
- publications page
- teaching page
- CV page
- contact page
- easy template switching through `_config.yml`

## 1. Run locally

### Prerequisites
You need:
- Git
- Ruby
- Bundler

GitHub recommends using Bundler to install and run Jekyll locally. Jekyll also supports local preview with `bundle exec jekyll serve --livereload`. If you are on Ruby 3 and hit a `webrick` error, this repository already includes `webrick` in the `Gemfile`.

### Linux / macOS
```bash
gem install bundler
bundle install
bundle exec jekyll serve --livereload
```

Then open:
```text
http://127.0.0.1:4000/
```

### Windows
Install Ruby with RubyInstaller, then in PowerShell:

```powershell
gem install bundler
bundle install
bundle exec jekyll serve --livereload
```

## 2. Switch templates

Open `_config.yml` and change:

```yml
template: classic
```

Available templates:
- `classic`
- `minimal`
- `serif`

Then restart the local server.

## 3. Customize content

### Main profile details
Edit:
- `_config.yml`
- `_data/profile.yml`

### Navigation
Edit:
- `_data/navigation.yml`

### Publications
Edit:
- `_data/publications.yml`

### Teaching
Edit:
- `_data/teaching.yml`

### News on homepage
Edit:
- `_data/news.yml`

## 4. Publish on GitHub Pages

### Option A: repository site
Create a repository, push this project, then enable **Pages** in the GitHub repository settings.

### Option B: personal site
Create a repository named:

```text
<your-github-username>.github.io
```

Push this project there and enable Pages.

A workflow is included at:

```text
.github/workflows/pages.yml
```

So you can publish via GitHub Actions.

## 5. Suggested edits for an academic website

Replace the placeholder content with:
- your name and position
- current institution
- research summary
- selected publications
- teaching/supervision
- downloadable CV PDF in `assets/`
- links to ORCID, Google Scholar, GitHub, LinkedIn

## 6. Typical workflow

```bash
git init
git add .
git commit -m "Initial academic website"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

## 7. Notes

This starter intentionally keeps the design light and easy to edit. The template switch is CSS-based, which makes it easy to keep your content while changing the look.


## 8. Ruby version note

This starter now uses a modern Jekyll 4 setup for local development and GitHub Actions deployment.

If you already installed Ruby 3.4 and see warnings or startup errors from old `github-pages` / Jekyll 3 dependencies, use the updated `Gemfile` in this repository and run:

```bash
rm -f Gemfile.lock
bundle install
bundle exec jekyll serve --livereload
```

If you prefer to match the GitHub Pages dependency stack exactly, GitHub Pages currently lists Ruby 3.3.4 in its dependency versions page.
