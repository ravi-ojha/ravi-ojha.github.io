<script lang="ts">
  import PageHead from '$lib/components/seo/page-head.svelte'

  const title = 'Privacy Policy · Idiom of the Day'
  const description =
    'Privacy policy for the Idioms and Phrases Chrome extension. Local-only storage; no accounts, analytics, or developer-operated servers.'
  const ogImage = 'https://www.rookieslab.com/posts/rookieslab-og.jpg'
  const formUrl =
    'https://docs.google.com/forms/d/e/1FAIpQLScVjaKuNorC1o71Hiw0mIyWx-rJ7-6vqwe_5oh65jt5vIDIhA/viewform'
</script>

<svelte:head>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link
    href="https://fonts.googleapis.com/css2?family=Old+Standard+TT:ital,wght@0,400;0,700;1,400&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<PageHead {title} {description} {ogImage} path="/projects/idiom-of-the-day/privacy" />

<main class="idiom-page">
  <header class="mb-6">
    <h2>IDIOM OF THE DAY</h2>
    <h3>Privacy Policy for Idioms and Phrases</h3>
    <p class="updated">Last updated: 2026-09-01</p>
  </header>

  <p class="mt-4 leading-tight">
    Idioms and Phrases replaces the Chrome new tab page with an idiom of the day and shortcuts to
    sites you already visit often.
  </p>

  <section>
    <h2>WHAT DATA WE COLLECT</h2>
    <p class="mt-4 leading-tight">
      This extension does not collect accounts, names, emails, or analytics.
    </p>
    <p class="mt-4 leading-tight">It stores only:</p>
    <ul>
      <li>
        Today’s idiom (the phrase, meaning, and examples) so every new tab shows the same one until
        the next day
      </li>
      <li>
        A local list of recently shown idiom titles so the daily pick does not repeat too soon
      </li>
    </ul>
    <p class="mt-4 leading-tight">
      It also reads Chrome’s most-visited sites list on your device so the new tab can show shortcut
      links and their site icons. That list never leaves your browser.
    </p>
  </section>

  <section>
    <h2>HOW DATA IS STORED</h2>
    <p class="mt-4 leading-tight">
      All of the above stays in Chrome’s local extension storage on this device. The extension does
      not use synced storage and does not send data to a developer-operated server.
    </p>
    <p class="mt-4 leading-tight">
      If Chrome’s built-in on-device language model is available, optional extra examples are
      generated on this device and are not stored.
    </p>
  </section>

  <section>
    <h2>HOW DATA IS USED</h2>
    <ul>
      <li>
        Local idiom storage keeps the daily phrase stable across new tabs and the toolbar popup
      </li>
      <li>The most-visited list is used only to render shortcut links on the new tab page</li>
    </ul>
  </section>

  <section>
    <h2>THIRD-PARTY SERVICES</h2>
    <p class="mt-4 leading-tight">
      This extension does not use analytics, advertising, or other third-party services.
    </p>
    <p class="mt-4 leading-tight">
      The new tab footer links to an optional
      <a href={formUrl} target="_blank" rel="noopener noreferrer">Google Form</a>
      if you choose to submit an idiom, and to the maintainer’s website. Those links open only when
      you click them.
    </p>
  </section>

  <section>
    <h2>DATA SHARING</h2>
    <p class="mt-4 leading-tight">Data is not sold or shared with third parties.</p>
  </section>

  <section>
    <h2>DATA RETENTION AND DELETION</h2>
    <p class="mt-4 leading-tight">
      Local data remains until you remove the extension or clear site/extension data in Chrome.
      Uninstalling the extension deletes its local storage.
    </p>
  </section>

  <section>
    <h2>CHANGES TO THIS POLICY</h2>
    <p class="mt-4 leading-tight">
      If storage or data practices change, this policy will be updated in the project repository.
    </p>
  </section>

  <section>
    <h2>CONTACT</h2>
    <p class="mt-4 leading-tight">
      Maintainer:
      <a href="https://raviojha.com" target="_blank" rel="noopener noreferrer">Ravi Ojha</a>
    </p>
    <p class="mt-4 leading-tight">
      Submit an idiom or a question:
      <a href={formUrl} target="_blank" rel="noopener noreferrer">Google Form</a>
    </p>
  </section>

  <footer>
    <div class="right-footer">
      <a href="/projects/idiom-of-the-day">Idiom of the Day</a>
      · Maintained by
      <a href="/" target="_blank">Ravi Ojha</a>
    </div>
  </footer>
</main>

<style>
  :global(body) {
    font-family: 'Old Standard TT', serif;
    font-weight: 400;
  }

  .idiom-page {
    margin-top: 40px;
    max-width: 960px;
    margin-right: auto;
    margin-left: auto;
    padding: 0 20px;
  }

  h2 {
    font-size: 26px;
    font-weight: 100;
    color: #ccc;
    letter-spacing: 1px;
    font-family: Arial, Helvetica, sans-serif;
  }

  section {
    margin-top: 2.5rem;
  }

  h3 {
    font-size: 22px;
    font-weight: 100;
  }

  p,
  ul {
    font-size: 20px;
  }

  ul {
    margin: 0.75rem 0 0 1.25rem;
    padding: 0;
  }

  li {
    margin-bottom: 0.5rem;
    line-height: 1.35;
  }

  .updated {
    font-size: 14px;
    color: #ccc;
    font-family: Arial, Helvetica, sans-serif;
    letter-spacing: 0.5px;
    margin-top: 0.5rem;
  }

  section a {
    color: inherit;
    text-underline-offset: 2px;
  }

  footer {
    margin-top: 40px;
    font-size: 12px;
    color: #ccc;
    font-family: Arial, Helvetica, sans-serif;
    text-transform: uppercase;
    padding-bottom: 40px;
  }

  footer a {
    cursor: pointer;
    text-decoration: none;
    color: #ccc;
  }

  footer a:visited,
  footer a:focus {
    cursor: pointer;
    text-decoration: none;
    color: #ccc;
  }

  footer a:hover {
    cursor: pointer;
    text-decoration: none;
    color: #aaa;
  }

  :global(.dark) .idiom-page h3,
  :global(.dark) .idiom-page p,
  :global(.dark) .idiom-page li {
    color: #e5e5e5;
  }
</style>
