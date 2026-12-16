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
- Its requests come only from the Google Cloud addresses below
  (`us-central1`, Iowa, USA). A request with this User-Agent from any other
  address is not ours. The same list, one address a line, is at
  [ips.txt](ips.txt). When a machine of the crawl starts again with a new
  address, the address is added here within minutes. The addresses are ours
  only while a crawl runs: the current one began on 2026-12-13 and ends
  about 2026-12-18.

<!-- addresses: written by update-ips.sh -->
```
35.206.87.178
35.206.97.182
35.208.1.49
35.208.13.152
35.208.61.48
35.208.62.184
35.208.85.22
35.208.88.64
35.208.102.155
35.208.135.230
35.208.138.149
35.208.170.114
35.208.194.229
35.208.211.17
35.208.225.17
35.209.35.91
35.209.59.196
35.209.112.71
35.209.122.166
35.209.129.155
35.209.131.214
35.209.167.8
35.209.174.237
35.209.184.92
35.209.201.200
35.209.242.52
```
<!-- /addresses -->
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
