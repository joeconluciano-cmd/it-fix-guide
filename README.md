# IT Fix Guide

A searchable guide to common IT problems with simple, step-by-step fixes and clear advice on when to ask IT for help. Built from real IT support experience.

**Live demo:** https://joeconluciano-cmd.github.io/it-fix-guide/

## Features

- Search across problem titles, keywords, and steps
- Category filters: Network, Printer, Account, Email, Slow PC, Hardware, Software
- 15 guides, each with numbered steps and an "Ask IT for help if" note
- Dark and light themes with a manual switch (follows your device setting by default)
- Responsive, accessible (keyboard focus, labels, reduced motion support)
- Single file, no build step and no dependencies

## Guides included

Wi-Fi with no internet, slow Wi-Fi, VPN problems, printer offline, stuck print jobs, forgotten password, MFA code rejected, Outlook not syncing, email stuck in Outbox, slow or frozen computer, liquid spilled on laptop, laptop with no power, no display, app crashes, and browser problems.

## Run it locally

Open `index.html` in any browser. There is nothing to install.

## Add or edit a guide

Guides live in the `D` array inside the `<script>` tag in `index.html`. Each entry looks like this:

```js
{
  c: "Network",                    // category
  t: "Wi-Fi is slow",              // title
  k: "wifi slow speed lag",        // extra search keywords
  s: ["Step one.", "Step two."],   // steps
  e: "When to ask IT for help."    // escalation note
}
```

## Built with

HTML, CSS, and vanilla JavaScript, with help from Claude.

## Disclaimer

These steps are general guidance. Always follow your own organization's IT policy first.

## Author

Joe Luciano: [portfolio](https://joeluciano.framer.website/) · [LinkedIn](https://www.linkedin.com/in/joecon-luciano-126929246/)
