# pircrawl

`pircrawl` is a research web crawler run from the University of California,
Berkeley. If you found it in your server's logs, this page says what it is
for, what it takes, and how to keep it away.

Contact: pirwebcrawl@berkeley.edu

## What it is for

We are building a system for private web browsing. It uses private
information retrieval (PIR), a technique that lets someone fetch a web page
without the server learning which page was asked for. The crawl provides
the pages that the system serves in our experiments.

For these experiments we collect a snapshot of public web pages, about
50 TB in compressed form. If you do not want your site in it, see
"Exclusion and deletion" below: we remove it on request.

The pages are not used to train machine-learning models, and not to build
datasets for training them.

## How to recognise it

- User-Agent: `pircrawl/0.1 (+https://swlee.me/pircrawl/; pirwebcrawl@berkeley.edu)`
- Its requests come from Google Cloud addresses in the `us-central1`
  region (Iowa, USA).
- An earlier crawl, in December 2026, used the name `stylecrawl-pilot/0.1`.

## What it takes

- Public HTML pages, in English, that it reaches by following links from a
  site's home page.
- The stylesheets (CSS) those pages use.
- For each image on a page, its width and height only. To learn them it
  asks for the beginning of the image file and reads the size from the
  file's header. The image itself is not kept.

## What it does not take

- Images, video and audio are never stored.
- It does not log in, fill in or submit forms, or run scripts.
- It asks for nothing that `robots.txt` disallows.

## How to keep it away

Add this to your `robots.txt`:

```
User-agent: pircrawl
Disallow: /
```

A rule for `User-agent: *` is followed as well, and so is `Crawl-delay`.
The crawler reads `robots.txt` before anything else on a host.

## Exclusion and deletion

Write to pirwebcrawl@berkeley.edu with your domain name. We then

- put the domain, and everything under it, on a list of sites the crawler
  never asks for anything; and
- delete what was collected from it, if you ask for that.

We answer by email when it is done.
