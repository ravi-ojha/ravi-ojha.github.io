<script lang="ts">
  import PageHead from '$lib/components/seo/page-head.svelte'
  import Navbar from '$lib/components/navbar.svelte'
  import Footer from '$lib/components/footer.svelte'
</script>

<PageHead title="About" description="About Ravi Ojha - Software Engineer, AI engineering consultant, and blogger at Rookie's Lab" path="/about" />

<main>
  <Navbar />
  <div class="measure py-12 min-h-first-fold">
    <article class="prose">
      <blockquote>
        <p>
          "Writing doesn't just communicate ideas; it generates them. If you're bad at writing and don't like to do it, you'll miss out on most of the ideas writing would have generated." — Paul Graham
        </p>
      </blockquote>

      <div class="about-intro">
        <img
          src="/posts/me_itachi.jpg"
          alt="Ravi Ojha"
          class="profile-image"
        />
        <h2>Who am I?</h2>
        <p>
          I'm Ravi Ojha, responsible for just about everything on this site. That's me, over to the right. I'm a Software Engineer by passion. A product person. These days, I spend most of my time building products, running them and figuring out what to build next.
        </p>
        <p>
          I started my career at HackerEarth and had a short stint at Flipkart. Since 2018, I've worked independently with several blockchain and fintech startups, building their products from the first commit to production scale -- backends, frontends, smart contracts, security and infrastructure. Somewhere along the way, I became more interested in the product as a whole than just the code behind it. Engineering, product, infrastructure, talking to users, growth -- I like being involved in all of it.
        </p>
        <p>
          These days, I work as an AI engineering consultant, helping companies build and automate their systems with AI -- agents, internal tools and automations that take repetitive work off their teams' plates. I also built <a href="https://ticketping.com/" target="_blank" rel="noopener">Ticketping</a>, a helpdesk that started because I simply wanted to talk to users of my websites directly from Slack.
        </p>
        <p>
          If there's something in your team you'd like to automate with AI, reach out on <a href="https://www.linkedin.com/in/raviojha/" target="_blank" rel="noopener">LinkedIn</a>.
        </p>
        <p>
          I keep building smaller things on the side too. Some turn into products, some remain weekend projects and some quietly disappear after I've satisfied my curiosity. Over the years that list has included an <a href="/projects/idiom-of-the-day">Idioms &amp; Phrases Chrome extension</a>, <a href="https://github.com/ravi-ojha/startuptoolbox" target="_blank" rel="noopener">StartupToolbox</a>, <a href="https://www.serif.sh/" target="_blank" rel="noopener">serif.sh</a>, <a href="https://botprompts.fyi/" target="_blank" rel="noopener">BotPrompts.fyi</a> and a bunch of things that probably don't deserve a mention here.
        </p>
        <p>
          Lately, I've also been spending an unreasonable amount of time with AI coding agents. I write considerably less code by hand now, while somehow building more software than before. All of my life, I avoided being a manager and now I'm managing a bunch of AI agents lol..
        </p>
        <p>
          I started Rookie's Lab in 2012 as a freshman in college to rant about extra-curricular activities. It also served as an excuse to practice the art of writing. I started with graphic designs. Then I became a competitive programming fanatic. Later, I got introduced to Python in an online course offered by MIT. After graduation, I started writing about software engineering because that's what I ended up doing for a living.
        </p>
        <p>
          A decade later, the subjects have changed a bit. I don't do competitive programming anymore and rarely open Photoshop, but I'm still building things and jumping into random rabbit holes. So I suppose the purpose of this site hasn't changed all that much.
        </p>
        <p>
          As to the part of practicing the art of writing, it's been a mild success so far. I still shy away in embarrassment when I read some of my earlier posts. Maybe, that's a measure of progress. And, from the quote above, I still believe writing helps me generate ideas, other than communicating with the audience.
        </p>
      </div>

      <h2>Life penned down</h2>
      <ul>
        <li><a href="/posts/ravi-ojha-computer-science-svnit-surat-life-post">Four years of graduation</a></li>
        <li><a href="/posts/hobbyist-competitive-programmer-to-software-engineer-at-hackerearth">Starting career as a Software Engineer</a></li>
        <li><a href="/posts/what-it-takes-to-develop-test-and-release-a-software-product">A quarter year of a Software Engineer's life at a startup</a></li>
      </ul>

      <h2>Side projects</h2>
      <ul>
        <li><a href="/projects/idiom-of-the-day">Idioms &amp; Phrases</a></li>
        <li><a href="https://github.com/ravi-ojha/startuptoolbox" target="_blank" rel="noopener">StartupToolbox</a></li>
        <li><a href="https://botprompts.fyi/" target="_blank" rel="noopener">BotPrompts</a></li>
        <li><a href="https://www.serif.sh/" target="_blank" rel="noopener">serif.sh</a></li>
        <li><a href="https://babytyping.vercel.app/" target="_blank" rel="noopener">Baby Typing</a> — vibe coded</li>
        <li><a href="https://towebp.vercel.app/" target="_blank" rel="noopener">png2webp</a> — a minimal converter</li>
      </ul>

      <h2>Libraries</h2>
      <ul>
        <li>
          <a href="https://www.npmjs.com/package/prettier-plugin-svelte-isort" target="_blank" rel="noopener">prettier-plugin-svelte-isort</a>
          <span> · </span>
          <a href="https://github.com/ravi-ojha/svelte-isort" target="_blank" rel="noopener">GitHub</a>
        </li>
        <li>
          <a href="https://pypi.org/project/django_cron_django5/" target="_blank" rel="noopener">django-cron-django5</a>
          — 13k monthly downloads
        </li>
        <li>
          <a href="https://pypi.org/project/unique-names-generator/" target="_blank" rel="noopener">unique-names-generator</a>
          — 45k monthly downloads
        </li>
      </ul>

      <h2>Around the Internet</h2>
      <ul>
        <li><a href="https://x.com/raviojhax" target="_blank" rel="noopener">X</a></li>
        <li><a href="https://www.linkedin.com/in/raviojha/" target="_blank" rel="noopener">LinkedIn</a></li>
        <li><a href="https://github.com/ravi-ojha" target="_blank" rel="noopener">GitHub</a></li>
      </ul>

      <h2>My posts on other websites</h2>
      <ul>
        <li><a href="https://www.hackerearth.com/getstarted-competitive-programming/" target="_blank" rel="noopener">The Complete Reference to Competitive Programming</a></li>
        <li><a href="https://www.hackerearth.com/blog/top-7-algorithms-data-structures-every-programmer-know" target="_blank" rel="noopener">Top 7 algorithms and data structures every programmer should know about</a></li>
        <li><a href="https://engineering.hackerearth.com/2017/03/07/leveraging-reactjs-in-hackerearth-assessment-environment/" target="_blank" rel="noopener">Leveraging ReactJS in HackerEarth Assessment Environment</a></li>
        <li><a href="https://dev.to/ivarojha/how-to-apply-for-software-engineering-internships-at-startups-4jfb" target="_blank" rel="noopener">How to apply for Software Engineering Internships at startups?</a></li>
      </ul>

      <h2>College days</h2>
      <p>
        I used to spend an unreasonable amount of time on competitive programming. These profiles are mostly fossils now, but they were a big part of those years.
      </p>
      <ul>
        <li><a href="https://www.codechef.com/users/raviojha2105" target="_blank" rel="noopener">CodeChef</a></li>
        <li><a href="https://www.hackerearth.com/@akatsuki/" target="_blank" rel="noopener">HackerEarth</a></li>
        <li><a href="https://codeforces.com/profile/raviojha2105" target="_blank" rel="noopener">Codeforces</a></li>
      </ul>

      <h2>"Rookie's Lab"?</h2>
      <p>
        I used to watch Dexter's Lab (I still do sometimes) and wanted to name it "&lt;something&gt; Lab".
      </p>
      <p>
        Back in 2012, I was a privacy freak and didn't like the idea of disclosing the man behind the blog. So using my name was not an option.
      </p>
      <p>
        Now, I was just a new kid in the world of blogging, a novice. Looked up "novice" on thesaurus for other words and hence "Rookie's Lab".
      </p>
      <p>
        The funny part is that the name still works. I'm still a rookie at something or the other.
      </p>
    </article>
  </div>
  <Footer />
</main>

<style>
  .about-intro {
    position: relative;
  }

  .profile-image {
    float: right;
    width: 140px;
    height: auto;
    margin: 0 0 1rem 1.5rem;
    border-radius: 8px;
    shape-outside: margin-box;
  }

  @media (max-width: 480px) {
    .profile-image {
      float: none;
      display: block;
      margin: 0 auto 1.5rem auto;
      width: 160px;
    }
  }
</style>
