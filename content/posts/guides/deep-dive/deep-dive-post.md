---
title: "Deep dive: folder categories"
date: 2024-02-14
tags: ["markdown"]
description: This file lives two folders deep and still shows up under Guides — with explicit front matter overriding every fallback.
---
# Heading Beta (ignored — front matter title wins)

This post is at `posts/guides/deep-dive/deep-dive-post.md`. Because categories are folder-driven, it appears under **Guides** (its top-level folder) *and* on the Deep Dive subfolder page. Its summary above comes from the front-matter `description`, its date is pinned to 2024-02-14 even though the file was committed later, and its toolbar/card title is “Deep dive: folder categories” instead of the heading.

Front matter is there when you want it — just never required.
