---
title: What is RSS?
description: RSS lets you follow a website without signing up for it or giving it your email address.
---

RSS lets you follow a website without signing up for it or giving it your email address. The name usually stands for *Really Simple Syndication*.

## How it works

A site publishes a small file, called a feed, that lists its latest posts. You give the address of that file to an app called a feed reader. The reader checks the file from time to time and shows you anything new.

One entry in a feed looks roughly like this:

```xml
<entry>
  <title>What is RSS?</title>
  <link href="https://example.com/what-is-rss/"/>
  <published>2026-12-31</published>
</entry>
```

You never have to read that file yourself. It's written for the reader app.

## Why use it

- **You choose the sources.** Most readers simply show posts in order, newest first.
- **It's easy to leave.** The site doesn't have your email address, so you unsubscribe by deleting the feed from your app.
- **It works across sites.** Blogs, news sites and most podcasts publish feeds, so one app can follow them all.

## Try it

1. Install a feed reader, such as [Feedly](https://feedly.com/), [NetNewsWire](https://netnewswire.com/) or [Thunderbird](https://www.thunderbird.net/).
2. Add this address: <{{ '/feed.xml' | absolute_url }}>
3. New posts from this site will appear in the app.

Strictly speaking, this site's feed uses Atom, a newer format that does the same job. Feed readers understand both.
