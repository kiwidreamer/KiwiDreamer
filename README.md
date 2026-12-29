<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>BullseyePM — Bugs and feature requests, right on target</title>
  <meta name="description" content="BullseyePM is a Mac app for running a software project: report bugs, collect feature requests, move them across a board and see progress at a glance.">
  <meta name="color-scheme" content="light dark">
  <meta name="theme-color" content="#E23B2E">
  <meta property="og:title" content="BullseyePM — Bugs and feature requests, right on target">
  <meta property="og:description" content="A Mac app for tracking a software project's bug reports and feature requests.">
  <meta property="og:image" content="images/board.png">
  <link rel="icon" type="image/png" href="images/favicon.png">
  <link rel="apple-touch-icon" href="images/logo.png">
  <link rel="stylesheet" href="styles.css">
</head>
<body>

  <header class="site-header">
    <div class="wrap header-row">
      <a class="brand" href="#top" aria-label="BullseyePM home">
        <img src="images/logo.png" alt="" width="36" height="36">
        <span>BullseyePM</span>
      </a>
      <nav class="site-nav" aria-label="Main">
        <a href="#features">Features</a>
        <a href="#claude">Claude</a>
        <a href="#privacy">Your data</a>
        <a class="button button-small" href="https://apps.apple.com/us/app/bullseyepm/id6842574230?mt=12">App Store</a>
      </nav>
    </div>
  </header>

  <main id="top">

    <!-- Hero -->
    <section class="hero">
      <div class="wrap hero-text">
        <a class="pill" href="#claude"><span class="pill-new">New</span> Claude can now file bugs for you</a>
        <h1>Bugs and feature requests,<br><span class="accent">right on target.</span></h1>
        <p class="lead">BullseyePM is a Mac app for running a software project. Report bugs, collect feature
          requests, move them across a board and see how every release is going at a glance.</p>
        <div class="actions">
          <a class="button" href="https://apps.apple.com/us/app/bullseyepm/id6842574230?mt=12">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5.5 8.5h13l-1 11.5h-11z"/><path d="M9 10V7a3 3 0 0 1 6 0v3"/></svg>
            Find it in the App Store
          </a>
          <a class="button button-quiet" href="#features">See what it does</a>
        </div>
        <p class="fine">Version 1.3.1 · macOS 14 Sonoma or later · Apple silicon and Intel</p>
      </div>
      <div class="wrap">
        <figure class="shot shot-hero">
          <picture>
            <source srcset="images/board-dark.png" media="(prefers-color-scheme: dark)">
            <img src="images/board.png" width="1800" height="1172"
                 alt="The BullseyePM board: bugs and feature requests in Open, In Progress, In Review and Done columns">
          </picture>
        </figure>
      </div>
    </section>

    <!-- Feature grid -->
    <section class="section" id="features">
      <div class="wrap">
        <div class="section-head">
          <p class="eyebrow">Features</p>
          <h2>Everything a small team needs to ship</h2>
          <p>No setup, no server to run and nothing to learn. Open it and start tracking.</p>
        </div>

        <div class="grid">
          <article class="card">
            <div class="icon icon-bug"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="7" y="7" width="10" height="13" rx="5"/><path d="M9 7.5a3 3 0 0 1 6 0M3.5 12H7m10 0h3.5M4.5 7.5 7.5 9m12-1.5L16.5 9M4.5 17.5l3-1.5m12 1.5-3-1.5M12 11v8"/></svg></div>
            <h3>Bug reports that say what happened</h3>
            <p>What went wrong, the steps to reproduce it, the version it happened on, screenshots and a priority,
              all in one place. Every change is kept in the bug's activity.</p>
          </article>
          <article class="card">
            <div class="icon icon-feature"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3.5 13.8 9l5.7 1.8-5.7 1.8L12 18.5l-1.8-5.9-5.7-1.8L10.2 9z"/><path d="M18.5 15.5l.8 2.2 2.2.8-2.2.8-.8 2.2-.8-2.2-2.2-.8 2.2-.8z"/></svg></div>
            <h3>Feature requests with votes</h3>
            <p>Note who asked for each idea, let the team vote, and plan the popular ones into a release.</p>
          </article>
          <article class="card">
            <div class="icon icon-board"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3.5" y="4.5" width="17" height="15" rx="2.5"/><path d="M9.2 4.5v15m5.6-15v15"/></svg></div>
            <h3>A board for the whole team</h3>
            <p>Drag work from Open to In Progress, In Review and Done. Filter by bugs or features, priority,
              person or milestone, and search everything.</p>
          </article>
          <article class="card">
            <div class="icon icon-flag"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5.5 21V4m0 0h11l-2 4 2 4h-11"/></svg></div>
            <h3>Milestones and an overview</h3>
            <p>Group work into releases with due dates, and see open work by priority, where everything stands
              and who's working on what.</p>
          </article>
          <article class="card">
            <div class="icon icon-photo"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3.5" y="5" width="17" height="14" rx="2.5"/><circle cx="9" cy="10" r="1.7"/><path d="m4 17 5-4.5 3.5 3 3-2.5 4.5 4"/></svg></div>
            <h3>Screenshots built in</h3>
            <p>Drag a picture onto a bug, paste one with ⌘V, or drop the thumbnail macOS shows after ⇧⌘4.
              Click to see it large.</p>
          </article>
          <article class="card">
            <div class="icon icon-team"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="9" cy="8.5" r="3.2"/><path d="M3.5 19a5.5 5.5 0 0 1 11 0"/><circle cx="16.8" cy="9.5" r="2.5"/><path d="M15.5 14.2A4.5 4.5 0 0 1 21 18.5"/></svg></div>
            <h3>Your team, signed in</h3>
            <p>Everyone signs in with their own password, so you always know who reported what. See who's on
              which project at a glance.</p>
          </article>
          <article class="card">
            <div class="icon icon-db"><svg viewBox="0 0 24 24" aria-hidden="true"><ellipse cx="12" cy="6" rx="7" ry="2.6"/><path d="M5 6v12c0 1.4 3.1 2.6 7 2.6s7-1.2 7-2.6V6M5 12c0 1.4 3.1 2.6 7 2.6s7-1.2 7-2.6"/></svg></div>
            <h3>Share through your own database</h3>
            <p>Point several Macs at a MariaDB or MySQL database you control. Changes arrive within seconds,
              over an encrypted connection, and keep working offline.</p>
          </article>
          <article class="card">
            <div class="icon icon-moon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19.5 14.5A8 8 0 0 1 9.5 4.5a8 8 0 1 0 10 10z"/></svg></div>
            <h3>Light, dark and Liquid Glass</h3>
            <p>Made for the Mac: light and dark looks, and on macOS 26 the sidebar and panels float as glass.</p>
          </article>
          <article class="card">
            <div class="icon icon-export"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 15V4m0 0L8 8m4-4 4 4M5 13v5.5A1.5 1.5 0 0 0 6.5 20h11a1.5 1.5 0 0 0 1.5-1.5V13"/></svg></div>
            <h3>Export to a spreadsheet</h3>
            <p>Save every bug and feature request in a project as a CSV file for reports, reviews or a
              spreadsheet.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Showcase rows -->
    <section class="section section-tint">
      <div class="wrap showcase">
        <div class="row">
          <div class="row-text">
            <p class="eyebrow">Details</p>
            <h2>Every detail of a bug, in one panel</h2>
            <p>Open a card and everything is there: status, priority, who it's assigned to, the release it's
              planned for, labels, screenshots, steps to reproduce, comments and the full activity.</p>
            <ul class="ticks">
              <li>Change anything right where you read it</li>
              <li>See who created it and when</li>
              <li>Comments and history stay with the bug</li>
            </ul>
          </div>
          <figure class="shot"><img src="images/detail.png" width="1400" height="912" loading="lazy"
            alt="A bug's details panel next to the board, with status, priority, assignee, labels and two screenshots"></figure>
        </div>

        <div class="row row-flip">
          <div class="row-text">
            <p class="eyebrow">Reporting</p>
            <h2>Report a bug in seconds</h2>
            <p>⌘N opens a short form with just the right questions. Paste a screenshot, pick a priority and
              it's on the board, numbered like WEB-17 so everyone can talk about it.</p>
          </div>
          <figure class="shot"><img src="images/newbug.png" width="1400" height="912" loading="lazy"
            alt="The Report a bug form with title, what happened, steps to reproduce, environment and screenshots"></figure>
        </div>

        <div class="row">
          <div class="row-text">
            <p class="eyebrow">Overview</p>
            <h2>See where everything stands</h2>
            <p>One screen shows open bugs and feature requests, what's being worked on, how each milestone is
              going and what changed recently. Click anything to open it.</p>
          </div>
          <figure class="shot"><img src="images/overview.png" width="1400" height="912" loading="lazy"
            alt="The overview screen with counts, a chart of open work by priority, a status ring and milestone progress"></figure>
        </div>

        <div class="row row-flip">
          <div class="row-text">
            <p class="eyebrow">Made for the Mac</p>
            <h2>At home in light or dark</h2>
            <p>BullseyePM follows your Mac's appearance, or you choose. Keyboard shortcuts for everything you
              do often, and menus where you expect them.</p>
          </div>
          <figure class="shot"><img src="images/dark.png" width="1400" height="912" loading="lazy"
            alt="The BullseyePM board in dark mode"></figure>
        </div>
      </div>
    </section>

    <!-- Claude -->
    <section class="section" id="claude">
      <div class="wrap claude">
        <div class="claude-text">
          <p class="eyebrow">New in 1.3</p>
          <h2>Let Claude file it for you</h2>
          <p>BullseyePM comes with a plugin for Claude Code. Ask in plain words and Claude makes the project,
            writes up the bug report or feature request, and moves work along when it's fixed. It shows up in
            BullseyePM within a second.</p>
          <div class="chat">
            <p class="bubble">“Report a bug in Storefront Web App: checkout does nothing in Safari.”</p>
            <p class="bubble bubble-reply">Added bug report <b>WEB-17</b> “Checkout button does nothing in Safari”, priority High.</p>
          </div>
          <p class="small">Help ▸ Connect Claude… in BullseyePM shows the two lines to paste into Terminal:</p>
          <pre class="terminal" aria-label="Terminal commands"><code><span class="prompt">$</span> claude plugin marketplace add "/Applications/<wbr>BullseyePM.app/<wbr>Contents/<wbr>Resources/<wbr>ClaudePlugin"
<span class="prompt">$</span> claude plugin install bullseyepm@kiwidreamer</code></pre>
          <p class="small">Claude's changes are recorded as made by you, “through Claude”. It can't delete anything.</p>
        </div>
        <figure class="shot shot-claude"><img src="images/claude.png" width="1276" height="1189" loading="lazy"
          alt="BullseyePM's Connect Claude window with three steps and buttons to copy the commands"></figure>
      </div>
    </section>

    <!-- Privacy -->
    <section class="section section-tint" id="privacy">
      <div class="wrap">
        <div class="section-head">
          <p class="eyebrow">Your data</p>
          <h2>Your projects stay yours</h2>
        </div>
        <div class="grid grid-3">
          <article class="card card-plain">
            <h3>Saved on your Mac</h3>
            <p>Projects are saved automatically in BullseyePM's own private folder. No account and no cloud
              service needed.</p>
          </article>
          <article class="card card-plain">
            <h3>Or on your own server</h3>
            <p>To share with your team, BullseyePM uses a database you choose and run, over an encrypted
              connection. Its password stays in your Mac's Keychain.</p>
          </article>
          <article class="card card-plain">
            <h3>Passwords never stored</h3>
            <p>Sign-in passwords are kept only as a salted, one-way fingerprint, and the app runs in macOS's
              App Sandbox.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Get it -->
    <section class="section" id="download">
      <div class="wrap">
        <div class="download">
          <img src="images/logo.png" alt="" width="112" height="112">
          <h2>Get BullseyePM for your Mac</h2>
          <p>BullseyePM is in the Mac App Store, which installs it and keeps it up to date. It starts with an
            example project, so you can try everything straight away.</p>
          <a class="button button-large" href="https://apps.apple.com/us/app/bullseyepm/id6842574230?mt=12">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5.5 8.5h13l-1 11.5h-11z"/><path d="M9 10V7a3 3 0 0 1 6 0v3"/></svg>
            Find it in the App Store
          </a>
          <ul class="specs">
            <li>Version 1.3.1</li>
            <li>macOS 14 Sonoma or later</li>
            <li>Apple silicon and Intel</li>
          </ul>
        </div>
      </div>
    </section>

  </main>

  <footer class="site-footer">
    <div class="wrap footer-row">
      <div class="brand brand-footer">
        <img src="images/logo.png" alt="" width="28" height="28">
        <span>BullseyePM</span>
      </div>
      <nav class="footer-nav" aria-label="Footer">
        <a href="#features">Features</a>
        <a href="#claude">Claude</a>
        <a href="https://apps.apple.com/us/app/bullseyepm/id6842574230?mt=12">App Store</a>
        <a href="mailto:jandals@kiwidreamer.com">Contact</a>
      </nav>
      <p class="copyright">© 2026 Kiwi Dreamer Consulting LLC. BullseyePM is a name belonging to Kiwi Dreamer
        Consulting LLC. Mac and macOS are trademarks of Apple Inc. Claude is a trademark of Anthropic.</p>
    </div>
  </footer>

</body>
</html>
