---
title  : jekyll
layout : default
parent : Linux Packages
---

# {{ page.title }}
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Overview

Using [`bretfisher/jekyll-serve`](https://hub.docker.com/r/bretfisher/jekyll/) in Docker lets you preview a Jekyll site locally without installing Ruby or Jekyll on your host machine.

* **Docker Hub:** [https://hub.docker.com/r/bretfisher/jekyll/](https://hub.docker.com/r/bretfisher/jekyll/)

If you hit a missing `bigdecimal` error on startup (caused by newer Ruby versions removing `bigdecimal` from default gems), add `gem "bigdecimal"` to your `Gemfile` so Bundler includes it.

## 1. Pull the `jekyll-serve` Image

Pull the Docker image ahead of time:

```bash
docker pull bretfisher/jekyll-serve
```

## 2. Go to Your Jekyll Site Folder

Change into your Jekyll project directory:

```bash
cd /path/to/your/jekyll-site
```

## 3. Add `bigdecimal` to `Gemfile` (If Needed)

If Jekyll fails to start with a `cannot load such file -- bigdecimal` error, add `gem "bigdecimal"` to your `Gemfile`:

```ruby
gem "bigdecimal"
```

## 4. Run and Serve the Site

Mount your current project folder into `/site` and map a host port (such as `8080` or `4000`) to container port `4000`:

```bash
docker run --rm -it -p 8080:4000 -v "$(pwd)":/site bretfisher/jekyll-serve
```

Open `http://localhost:8080` in your browser to view the site. Edits to your Markdown or config files trigger automatic rebuilds while the container is running.