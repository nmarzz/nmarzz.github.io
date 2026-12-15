---
layout: "single"
title: "Publications"
url: "/publications"
---

<style>
  #bibtex_display ul {
    list-style: none;
    padding-left: 0;
  }
  #bibtex_display h2 {
    font-size: 1em;
    font-weight: 600;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    opacity: 0.5;
    margin-top: 2em;
    margin-bottom: 0.75em;
    border-bottom: 1px solid currentColor;
    padding-bottom: 0.3em;
  }
  #bibtex_display li {
    margin-bottom: 1.4em;
    line-height: 1.6;
  }
  .pub-links {
    margin-top: 0.3em;
  }
  .pub-links details { display: inline; }
  .pub-links summary { cursor: pointer; }
  .pub-links a, .pub-links summary {
    display: inline-block;
    font-size: 0.78em;
    font-weight: 500;
    border: 1px solid currentColor;
    border-radius: 3px;
    padding: 1px 7px;
    margin-right: 4px;
    text-decoration: none;
    opacity: 0.75;
    transition: opacity 0.15s;
  }
  .pub-links a:hover, .pub-links summary:hover {
    opacity: 1;
    text-decoration: none;
  }
  .pub-title {
    color: #4a6fa5;
  }
  body.dark .pub-title {
    color: #7aafd4;
  }
  .pub-links pre {
    margin-top: 0.6em;
    font-size: 0.82em;
    padding: 0.8em 1em;
    border-radius: 4px;
    overflow-x: auto;
    border: 1px solid currentColor;
    opacity: 0.7;
  }
</style>

{{< publications >}}
