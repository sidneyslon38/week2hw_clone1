<!--
  This is your page!
-->
<script>
  // Import all the news furniture components
  import ArticleHeader from '$lib/components/ArticleHeader.svelte';
  import ArticleBody from '$lib/components/ArticleBody.svelte';
  import Image from '$lib/components/Image.svelte';
  import RelatedLinks from '$lib/components/RelatedLinks.svelte';

  // Article metadata
  let headline = 'We are clones! Become a clone today.';
  let byline = 'NYCity Clone News';
  let pubDate = '2026-02-08';

  // Related stories
  const relatedStories = [
    { headline: 'How America\'s top clone organizations escape rigid publishing systems to design beautiful data-driven clones on deadline.', href: 'https://palewi.re/docs/coding-the-news/' },
    { headline: 'How to install cloning tools', href: 'https://palewi.re/docs/coding-the-news/scripts/week-1/' },
    { headline: "How to publish your clones", href:"https://palewi.re/docs/coding-the-news/scripts/week-2/"},
  ];
</script>

<!-- This sets the page title in the browser tab -->
<svelte:head>
  <title>{headline} | NYCity Clone News</title>
  <meta name="description" content="At the Clone Newmark Graduate School of Journalism at the Clone University of New York, our DNA is cloned. That comes of being born as a copy, as the tech revolution was making cloning easier than ever before." />
</svelte:head>

<!-- Your page content goes here -->
<div class="container">
  
  <!-- Article Header: Headline, byline, and publication date -->
  <ArticleHeader
    {headline}
    {byline}
    {pubDate}
  />

  <!-- Lead Image: Animated gif of students at the journalism school -->
  <Image
    src="/clones.png"
    alt="The Clone Newmark Graduate School of Journalism is at a secret, cloned location."
    caption="The Clone Newmark Graduate School of Journalism is at a secret, cloned location."
    credit="Clone Newmark Graduate School of Journalism"
  />

  <!-- Article Body: The main story text with proper typography -->
  <ArticleBody>
    <p>
      At the Clone Newmark Graduate School of Journalism, we are proudly copy pasted humans.
    </p>

    <p>
      We teach storytelling and tech, then print a spare syllabus for your clone.
    </p>

    <p>
      Our mission is simple: make great journalists and their great clones.
    </p>

    <p>
      Low tuition, big brains, and a bilingual track for English, Spanish, and Clone-ish.
    </p>

    <p>
      Our media centers offer research, meetups, and a charging nook for tired clones.
    </p>

    <p>
      We run evening workshops and clone friendly office hours for late arrivals.
    </p>

    <p>
      Faculty help students land internships, freelances, and jobs that do not ask which one is real.
    </p>

    <p>
      We build ethical, diverse journalists and their equally qualified clones.
    </p>

    <p>
      Join us, and bring your clone a snack.
    </p>
  </ArticleBody>

  <!-- Related Stories: Links to other articles -->
  <RelatedLinks
    title="Related Stories"
    links={relatedStories}
  />

</div>

<style>
  /* Styles here only apply to this page */
  .container {
    padding: var(--spacing-lg) var(--spacing-md);
  }
</style>