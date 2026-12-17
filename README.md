# Moin, I'm Gil

**Builder and software engineer in Berlin.** I do my best work as a hands-on engineer next to a founder or CTO: I take the hardest problem from design to production myself, as an individual contributor.

> **Open to:** Staff, Founding, or Product Engineer roles as an IC with direct ownership of outcomes.<br>
> [Résumé](https://gil.desmarais.de/resume) · [Get in touch](https://gil.desmarais.de/contact)
>
> 15 years shipping software · Berlin, hybrid, 99% remote · CET · German (native), English (C1)

I'm a versatile end-to-end engineer: backend, infrastructure and the tools around them, with agents in the loop.

[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![Rails](https://img.shields.io/badge/Rails-D30001?style=flat-square&logo=rubyonrails&logoColor=white)](https://rubyonrails.org/)
[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)](https://www.swift.org/)
[![WebAssembly](https://img.shields.io/badge/WASM-654FF0?style=flat-square&logo=webassembly&logoColor=white)](https://webassembly.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![MCP](https://img.shields.io/badge/MCP-191919?style=flat-square)](https://modelcontextprotocol.io/)

What pulls me in: audio and DSP, agent tooling and devtools, and the lower layers, like Ruby's `Set` in C.

## Start here

- 📰 **[html2rss](https://github.com/html2rss)**: turns websites into RSS feeds. It has been a Ruby gem since 2018 and is now an org with a [web app](https://github.com/html2rss/html2rss-web), a [config library](https://github.com/html2rss/html2rss-configs) with 200+ site configs, and a [docs site](https://html2rss.github.io/). I run it in production for myself.
  [![gem downloads](https://img.shields.io/gem/dt/html2rss?style=flat-square&label=gem%20downloads)](https://rubygems.org/gems/html2rss) [![docker pulls](https://img.shields.io/docker/pulls/html2rss/web?style=flat-square&label=docker%20pulls)](https://hub.docker.com/r/html2rss/web) [![gem stars](https://img.shields.io/github/stars/html2rss/html2rss?style=flat-square&label=gem)](https://github.com/html2rss/html2rss) [![web stars](https://img.shields.io/github/stars/html2rss/html2rss-web?style=flat-square&label=web)](https://github.com/html2rss/html2rss-web)
- 🎨 **[moodbar.rs](https://github.com/gildesmarais/moodbar.rs)**: audio DSP in Rust from one core: a CLI, WASM on [npm](https://www.npmjs.com/package/@moodbar/wasm) and a C ABI crate for mobile bindings. [Live demo](https://gildesmarais.github.io/moodbar.rs/)
- 🤖 **[omnifocus-mcp](https://github.com/gildesmarais/omnifocus-mcp)**: a Go MCP server for OmniFocus. One local binary, no account or API key.
- 🧰 **[dotfiles](https://github.com/gildesmarais/dotfiles)**: the skills, rules and admission gates I use with coding agents, maintained in the open.
- A DJ-prep app, closed source: SwiftUI on a Rust core, with BPM and key detection, spectral features and playlists that follow energy arcs.

## One change, end to end

1. **Design:** [an RFC](https://github.com/orgs/html2rss/discussions/1195) to decouple DOM parsing from heuristic scoring in html2rss auto-sourcing. The bottom-up traversal was tied to Nokogiri's tree and piled up per-site rules, so I proposed a staged pipeline instead.
2. **Delivery:** [html2rss#435](https://github.com/html2rss/html2rss/pull/435), merged. On the benchmark in the PR, wall time went from 0.84 s to 0.13 s (about 6x faster) and allocations from 843k to 460k.
3. **Code:** [the auto_source pipeline](https://github.com/html2rss/html2rss/tree/master/lib/html2rss/auto_source).

## Upstream

Status as of 2026-12-16.

- **ruby/ruby**: two fixes to `Set` in C. [`Set#^` no longer mutates its argument](https://github.com/ruby/ruby/commit/b5604833a3) (merged) and [`compare_by_identity` is preserved across Set operations](https://github.com/ruby/ruby/commit/f069efc3f6) (merged).
- **yotarok/flacenc-rs**: [fixed-block encoding with a non-multiple tail frame](https://github.com/yotarok/flacenc-rs/pull/255) (merged); decode and deinterleave performance in [#257](https://github.com/yotarok/flacenc-rs/pull/257) and [#258](https://github.com/yotarok/flacenc-rs/pull/258) (open).
- **navidrome/navidrome**: [respect `prefers-reduced-motion`](https://github.com/navidrome/navidrome/pull/2090) (merged).
- **whitequark/parser**: [accept UTF-8 string literals with non-UTF-8 byte escapes](https://github.com/whitequark/parser/pull/1097) (open).
- **kungfusheep/hue**: [sRGB gamma fix](https://github.com/kungfusheep/hue/pull/1) and [error surfacing](https://github.com/kungfusheep/hue/pull/2) (open).
- **MainasuK/Song-Rating**: [hotkeys to rate a song with a chosen number of stars](https://github.com/MainasuK/Song-Rating/pull/12), Swift in a macOS app for Music.app (merged, 2020).
- **hacken-in/hacken-in**: [alternative URLs for regions](https://github.com/hacken-in/hacken-in/pull/638), a Rails change with migrations (merged, 2016).
- **fedy2/yahoo-weather-java-api**: [`java.net.Proxy` support](https://github.com/fedy2/yahoo-weather-java-api/pull/6) (merged, 2013).

## Also built

- [jekyll-loading-lazy](https://github.com/gildesmarais/jekyll-loading-lazy): native `loading="lazy"` for Jekyll images, with no JavaScript. Legacy.
- [The Shrine](https://github.com/svenpanel/the-shrine-ng): a Flash-era soundboard, brought back as a PWA. I built it; it lives in the svenpanel org, which I own.
- [ansible-5-minutes-server](https://github.com/gildesmarais/ansible-5-minutes-server): a Ubuntu server in five minutes. Legacy.
- [awesome-stars](https://github.com/gildesmarais/awesome-stars): an auto-updated list of what I star.
- [discogs-bulk-comment-field-userscript](https://github.com/gildesmarais/discogs-bulk-comment-field-userscript): bulk-edits listing comments on Discogs. Legacy.

## Elsewhere

[![Website](https://img.shields.io/badge/gil.desmarais.de-000?style=flat-square&logo=astro&logoColor=white)](https://gil.desmarais.de)
[![Blog](https://img.shields.io/badge/blog-555?style=flat-square)](https://gil.desmarais.de/blog)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gildesmarais/)
[![SoundCloud](https://img.shields.io/badge/SoundCloud-FF5500?style=flat-square&logo=soundcloud&logoColor=white)](https://soundcloud.com/gildesmarais)
[![Sponsor](https://img.shields.io/badge/Sponsor-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/gildesmarais)

Off-screen: music, cycling, general aviation, movies. Cheers!

<img src="https://github-gil.goatcounter.com/count?p=/" alt="" width="1" height="1">
