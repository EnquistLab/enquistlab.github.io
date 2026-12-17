---
layout: page
title: news & press
nav_title: news
permalink: /news/
nav: true
nav_order: 4.5
_styles: |
  .section-jump-nav { display: none !important; }
  .news-shuffle-status {
    position: absolute;
    width: 1px;
    height: 1px;
    margin: -1px;
    padding: 0;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
    border: 0;
  }
---

<div class="news-page">
<figure class="munch-hero">
  <img src="{{ '/assets/img/art/munch_the_sun_1916.jpg' | relative_url }}"
       alt="Edvard Munch — The Sun, 1911, Munch Museum Oslo"
       loading="lazy">
  <figcaption>
    <em><a href="https://www.edvardmunch.org/the-sun.jsp" target="_blank" rel="noopener">The Sun</a></em> — Edvard Munch, 1911–1916. <a href="https://www.munchmuseet.no/" target="_blank" rel="noopener">Munch Museum</a>, Oslo. Public domain. Every photon captured by a leaf is the entry point of energy into the biosphere — powering metabolism, building structure, and driving the flows that sustain life from cell to ecosystem. Munch's radiating sun is not just a painterly gesture: it is the literal engine of the living world. The lab's work traces how that solar energy moves — from photosynthesis to plant growth, from individual organisms to forest canopies, from local communities to global patterns of biodiversity — and how its disruption under climate change is reshaping life on Earth.
  </figcaption>
</figure>

<button id="news-shuffle-btn" onclick="shuffleNewsSections()" aria-label="Shuffle news sections">&#x21C4; Shuffle sections</button>

<p id="news-shuffle-status" class="news-shuffle-status" role="status"></p>

<nav class="news-section-nav" aria-label="Jump to section">
  <a href="#climate-biodiversity">Climate Change &amp; Biodiversity</a>
  <a href="#forest-carbon">Forest Conservation &amp; Carbon</a>
  <a href="#scaling-ecology">Scaling &amp; Functional Ecology</a>
  <a href="#biodiversity-informatics">Biodiversity Informatics &amp; BIEN</a>
  <a href="#science-culture">Science Culture &amp; Synthesis</a>
</nav>

<div class="news-latest">
  <div class="news-latest__label">Recent</div>
  <div class="news-latest__strip">
    <a class="news-latest__item" href="https://news.arizona.edu/news/new-research-finds-even-cacti-are-severely-threatened-warmer-drier-world" target="_blank" rel="noopener"><img src="https://cdn.uanews.arizona.edu/s3fs-public/styles/az_large/public/2026-11/Saguaro-Sunset.jpeg.webp?VersionId=sY7MYc_O00qGHtJniGiQgYyMie8ysMvy&itok=6g_G3Fr2" alt="" loading="lazy" onerror="this.style.display='none'"><div class="news-latest__body"><span class="news-latest__date">November 2026</span><span class="news-latest__source">UA News</span><span class="news-latest__title">Even cacti are severely threatened in a warmer, drier world</span></div></a>
    <a class="news-latest__item" href="https://phys.org/news/2026-04-ease-food-energy-biodiversity-conflicts.html" target="_blank" rel="noopener"><img src="https://scx2.b-cdn.net/gfx/news/hires/2026/integrated-land-planni.jpg" alt="Integrated land planning for food, energy, and biodiversity" loading="lazy" onerror="this.style.display='none'"><div class="news-latest__body"><span class="news-latest__date">April 2026</span><span class="news-latest__source">Phys.org</span><span class="news-latest__title">Easing food, energy, and biodiversity conflicts</span></div></a>
    <a class="news-latest__item" href="https://www.sciencedaily.com/releases/2026/02/260208233836.htm" target="_blank" rel="noopener"><img src="https://www.sciencedaily.com/images/1920/forest-from-above.webp" alt="Forests changing fast" loading="lazy" onerror="this.style.display='none'"><div class="news-latest__body"><span class="news-latest__date">February 2026</span><span class="news-latest__source">ScienceDaily</span><span class="news-latest__title">Forests are changing fast and scientists are deeply concerned</span></div></a>
    <a class="news-latest__item" href="https://www.nationalacademies.org/projects/DELS-BEST-20-02/resources" target="_blank" rel="noopener"><img src="https://nap.nationalacademies.org/cover/27285/150dpi" alt="Research at Multiple Scales — National Academies publication cover" loading="lazy" onerror="this.style.display='none'"><div class="news-latest__body"><span class="news-latest__date">2025</span><span class="news-latest__source">National Academies</span><span class="news-latest__title">Research at Multiple Scales: A Vision for Continental Scale Biology</span></div></a>
    <a class="news-latest__item" href="https://news.arizona.edu/news/ecological-winners-why-some-species-dominate-planet" target="_blank" rel="noopener"><img src="https://cdn.uanews.arizona.edu/s3fs-public/2025-11/Boojum-DS_webcrop.jpg" alt="Boojum tree — ecological winners" loading="lazy" onerror="this.style.display='none'"><div class="news-latest__body"><span class="news-latest__date">November 2025</span><span class="news-latest__source">UA News</span><span class="news-latest__title">Ecological winners: Why some species dominate the planet</span></div></a>
    <a class="news-latest__item" href="https://www.quantamagazine.org/shark-data-suggests-animals-scale-like-geometric-objects-20251027/" target="_blank" rel="noopener"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/56/White_shark.jpg/480px-White_shark.jpg" alt="Great white shark — geometric scaling" loading="lazy" onerror="this.style.display='none'"><div class="news-latest__body"><span class="news-latest__date">October 2025</span><span class="news-latest__source">Quanta Magazine</span><span class="news-latest__title">Shark data suggests animals scale like geometric objects</span></div></a>
  </div>
</div>

<section class="news-theme">
  <div class="news-theme__head">
    <h2 id="climate-biodiversity">Climate Change &amp; Biodiversity</h2>
    <p>From dryland cacti to boreal canopies - how species and ecosystems respond to a warming, drying world.</p>
  </div>
  <div class="news-theme__grid">
    <article class="news-feature">
      <img src="https://cdn.uanews.arizona.edu/s3fs-public/styles/az_large/public/2026-11/Saguaro-Sunset.jpeg.webp?VersionId=sY7MYc_O00qGHtJniGiQgYyMie8ysMvy&itok=6g_G3Fr2" alt="A hiking trail winds through a forest of giant saguaro cacti lit by the sunset, with mountains and a clear blue sky behind" loading="lazy">
      <div class="news-feature__body">
        <div class="news-meta">November 12, 2026</div>
        <h3 class="news-title"><span class="news-source">University of Arizona News</span><a href="https://news.arizona.edu/news/new-research-finds-even-cacti-are-severely-threatened-warmer-drier-world" target="_blank" rel="noopener">New research finds that even cacti are severely threatened in a warmer, drier world</a></h3>
        <p class="news-feature__note">Coverage of <a href="https://www.nature.com/articles/s41586-026-11265-1" target="_blank" rel="noopener">Pillet et al. (2026)</a>, published in <em>Nature</em> (photo: Brian Enquist). Integrating severe-drought projections into distribution models for 993 cactus species shows that more than a quarter could lose at least 80% of their suitable habitat by 2100 — with losses projected to be especially severe in cactus diversity hotspots in Chile, Peru, and northeastern Brazil — potentially more than doubling the number of Critically Endangered cacti. The WIRED and IUCN stories below cover the same study, which extends the lab's 2022 <em>Nature Plants</em> analysis (New York Times, April 2022).</p>
      </div>
    </article>
    <div class="news-theme__cards">
      <article class="news-card"><div><div class="news-meta">November 15, 2026</div><h3 class="news-title"><span class="news-source">WIRED</span><a href="https://www.wired.com/story/droughts-are-getting-too-extreme-even-for-cactuses/" target="_blank" rel="noopener">It's Getting Too Dry for Even Cactuses to Survive</a></h3><p>Matt Simon on the same <em>Nature</em> study — Pillet et al. (2026).</p></div><img src="https://media.wired.com/photos/6af6e9401b752946d00e4918/4:3/w_960%2Cc_limit/extreme-heat-climate-change-cacti-cactus-extinction-biodiversity-risk-models.jpg" alt="Saguaro cacti silhouetted against dark storm clouds at dusk" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">November 11, 2026</div><h3 class="news-title"><span class="news-source">IUCN</span><a href="https://iucn.org/press-release/202611/severe-drought-worsens-climate-change-forecasts-cacti" target="_blank" rel="noopener">Severe drought worsens climate change forecasts for cacti</a></h3><p>IUCN press release on the same study. Photo: Mats Winberg.</p></div><img src="https://iucn.org/sites/default/files/styles/article_image/public/2026-11/17.jpg?itok=dxJElsfV" alt="A nectar-feeding bat hovering at the night-blooming flower of a Stenocereus griseus cactus" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">April 2026</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2026-04-ease-food-energy-biodiversity-conflicts.html" target="_blank" rel="noopener">Easing food, energy, and biodiversity conflicts</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2026/integrated-land-planni.jpg" alt="Integrated land planning for food, energy, and biodiversity" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">February 2026</div><h3 class="news-title"><span class="news-source">ScienceDaily</span><a href="https://www.sciencedaily.com/releases/2026/02/260208233836.htm" target="_blank" rel="noopener">Forests are changing fast and scientists are deeply concerned</a></h3></div><img src="https://www.sciencedaily.com/images/1920/forest-from-above.webp" alt="Forest canopy viewed from above" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">February 3, 2026</div><h3 class="news-title"><span class="news-source">Nature Plants | Research Briefing</span><a href="https://www.nature.com/articles/s41477-025-02213-4" target="_blank" rel="noopener">Fast-growing alien trees surge as slow native species decline worldwide</a></h3><p>Research briefing on <a href="https://www.nature.com/articles/s41477-025-02207-2" target="_blank" rel="noopener">Guo et al. (2026)</a>.</p></div><img src="https://www.sciencedaily.com/images/1920/forest-from-above.webp" alt="Forest canopy viewed from above" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">April 2022</div><h3 class="news-title"><span class="news-source">New York Times</span><a href="https://www.nytimes.com/2022/04/14/climate/cactus-climate-change.html" target="_blank" rel="noopener">Even the Cactus May Not Be Safe From Climate Change</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2022/cactus.jpg" alt="Cactus in desert" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">January 28, 2026</div><h3 class="news-title"><span class="news-source">Aarhus University | EurekAlert!</span><a href="https://www.eurekalert.org/news-releases/1114183" target="_blank" rel="noopener">Fast-growing trees are taking over the forests of the future and putting biodiversity and climate resilience under pressure</a></h3><p>University news release on the same study.</p></div><img src="https://www.sciencedaily.com/images/1920/forest-from-above.webp" alt="Forest canopy viewed from above" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">March 2022</div><h3 class="news-title"><span class="news-source">EurekAlert!</span><a href="https://www.eurekalert.org/news-releases/948375" target="_blank" rel="noopener">Increased heat and drought stunt tropical trees, a major carbon sink</a></h3></div><img src="https://mediasvc.eurekalert.org/Api/v1/Multimedia/50c57d87-c88b-4825-881f-9993bf451d7b/Rendition/thumbnail/Content/Public" alt="Tropical tree affected by heat and drought" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">September 2021</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2021-09-droughtmore-temperaturegoverns-diversity-life-earth.html" target="_blank" rel="noopener">Drought&mdash;more than temperature&mdash;governs diversity of life on Earth</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2021/drought.jpg" alt="Drought and plant diversity" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">January 2020</div><h3 class="news-title"><span class="news-source">Mongabay</span><a href="https://news.mongabay.com/2020/01/rare-plant-species-are-especially-vulnerable-to-climate-change-and-rarity-is-more-common-than-previously-understood/" target="_blank" rel="noopener">Rare plant species are especially vulnerable to climate change, and rarity is more common than previously understood</a></h3></div><img src="https://imgs.mongabay.com/wp-content/uploads/sites/20/2020/01/09134651/A-hybrid-E-woodii-x-E-natalensis_1210px.jpg" alt="Rare cycad plant" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">November 2019</div><h3 class="news-title"><span class="news-source">University of Arizona News</span><a href="https://news.arizona.edu/news/many-plant-species-are-very-rare-vulnerable-climate-change" target="_blank" rel="noopener">Many Plant Species Are Very Rare, Vulnerable to Climate Change</a></h3></div><img src="https://cdn.uanews.arizona.edu/s3fs-public/story-images/deforestation.jpg" alt="Deforestation" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">November 2019</div><h3 class="news-title"><span class="news-source">ScienceDaily</span><a href="https://www.sciencedaily.com/releases/2019/11/191127161235.htm" target="_blank" rel="noopener">Nearly 40% of plant species are very rare and are vulnerable to climate change</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/Dionaea_muscipula.jpg/960px-Dionaea_muscipula.jpg" alt="Venus flytrap (Dionaea muscipula) — an iconic rare and endemic plant species threatened by habitat loss" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">November 2019</div><h3 class="news-title"><span class="news-source">Forbes</span><a href="https://www.forbes.com/sites/davidbressan/2019/11/28/rare-plant-species-face-extinction-due-to-population-growth-and-climate-change/" target="_blank" rel="noopener">Rare Plant Species Face Extinction Due To World Population Growth And Climate Change</a></h3></div><img src="https://imageio.forbes.com/specials-images/imageserve/5de01c1ac283810006a33358/0x0.jpg?format=jpg&height=900&width=1600&fit=bounds" alt="Rare plant species face extinction" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">September 2019</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2019-09-tropics-boreal-temperature-ecosystem-functioning.html" target="_blank" rel="noopener">From the tropics to the boreal, temperature drives ecosystem functioning</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/2019/fromthetropi.jpg" alt="Temperature drives ecosystem functioning from tropics to boreal" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">2018</div><h3 class="news-title"><span class="news-source">University of Arizona News</span><a href="https://news.arizona.edu/news/hotter-and-drier-chance-extinction-forecasting-biodiversity-big-data" target="_blank" rel="noopener">Hotter and Drier With a Chance of Extinction: Forecasting Biodiversity With Big Data</a></h3></div><img src="https://cdn.uanews.arizona.edu/s3fs-public/Enquist-Photo-2-web.png" alt="Brian Enquist" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">October 2014</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2014-10-approach-biodiversity-resurrects.html" target="_blank" rel="noopener">A new approach to biodiversity resurrects old questions</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2014/8-anewapproach.jpg" alt="Researcher measuring plant traits in rainforest" loading="lazy"></article>
    </div>
  </div>
</section>

<section class="news-theme">
  <div class="news-theme__head">
    <h2 id="forest-carbon">Forest Conservation &amp; Carbon</h2>
    <p>Forests as climate infrastructure - quantifying the carbon value of protected lands and the cost of their loss.</p>
  </div>
  <div class="news-theme__grid">
    <article class="news-feature">
      <img src="https://imgs.mongabay.com/wp-content/uploads/sites/20/2023/06/07032621/Brazils-Florestal-Reserve-Adolpho-Ducke-1920.jpg" alt="Brazilian forest reserve" loading="lazy">
      <div class="news-feature__body">
        <div class="news-meta">June 2023</div>
        <h3 class="news-title"><span class="news-source">Mongabay</span><a href="https://news.mongabay.com/2023/06/protected-areas-store-a-years-worth-of-co%e2%82%82-emissions-study-reveals/" target="_blank" rel="noopener">Protected areas store a year's worth of CO₂ emissions, study reveals</a></h3>
        <p class="news-feature__note">New research quantifying the carbon held in globally protected forests and grasslands - a cornerstone finding for nature-based climate policy.</p>
      </div>
    </article>
    <div class="news-theme__cards">
      <article class="news-card"><div><div class="news-meta">September 2023</div><h3 class="news-title"><span class="news-source">World Economic Forum</span><a href="https://www.weforum.org/stories/2023/09/unesco-world-heritage-sites-biodiversity/" target="_blank" rel="noopener">UNESCO World Heritage Sites and Biodiversity</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Coral_reef_at_palmyra.jpg/480px-Coral_reef_at_palmyra.jpg" alt="Coral reef at Palmyra Atoll — UNESCO World Heritage sites as anchors for global biodiversity conservation" loading="lazy" onerror="this.closest('.news-card').style.gridTemplateColumns='1fr';this.style.display='none'"></article>
      <article class="news-card"><div><div class="news-meta">June 2023</div><h3 class="news-title"><span class="news-source">Inside Climate News</span><a href="https://insideclimatenews.org/news/01062023/nature-carbon-storage-solutions/" target="_blank" rel="noopener">New Research Shows Global Climate Benefits Of Protecting Nature, but It's Not a Silver Bullet</a></h3></div><img src="https://insideclimatenews.org/wp-content/uploads/2023/05/forest-getty-scaled.jpg" alt="Forest carbon storage" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">2023</div><h3 class="news-title"><span class="news-source">NAU News</span><a href="https://news.nau.edu/goetz-forest-research/" target="_blank" rel="noopener">Why protecting forests means reduced emissions at global scale</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/bc/Rainforest_Fatu_Hiva.jpg/960px-Rainforest_Fatu_Hiva.jpg" alt="Tropical rainforest, Fatu Hiva — dense forest canopy as global carbon sink" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">August 2022</div><h3 class="news-title"><span class="news-source">Mongabay</span><a href="https://news.mongabay.com/2022/08/protecting-global-forests-with-a-limited-budget-new-study-shows-where-and-when-to-start/" target="_blank" rel="noopener">Protecting global forests with a limited budget? New study shows where and when to start</a></h3></div><img src="https://imgs.mongabay.com/wp-content/uploads/sites/20/2022/06/17045519/sabah_RAB.jpg" alt="Borneo forest conservation" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">September 2021</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2021-09-impacts-deforestation-forest-biodiversity-amazon.html" target="_blank" rel="noopener">Study shows impacts of deforestation and forest burning on biodiversity in the Amazon</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2021/study-shows-the-impact-3.jpg" alt="Amazon deforestation" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">September 2021</div><h3 class="news-title"><span class="news-source">Mongabay</span><a href="https://news.mongabay.com/2021/09/fires-in-the-amazon-have-already-impacted-more-than-90-of-animal-and-plant-species-in-the-biome/" target="_blank" rel="noopener">Fires in the Amazon have already impacted 90% of plant and animal species</a></h3></div><img src="https://imgs.mongabay.com/wp-content/uploads/sites/20/2021/09/21161834/640px-Ateles_marginatus_Alta_Floresta_2-e1632241126367.jpeg" alt="Amazon spider monkey" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">November 2020</div><h3 class="news-title"><span class="news-source">Eos</span><a href="https://eos.org/articles/protected-areas-are-not-safe-from-climate-change" target="_blank" rel="noopener">Protected Areas Are Not Safe from Climate Change</a></h3></div><img src="https://eos.org/wp-content/uploads/2020/11/giraffes-elephants.jpg" alt="Giraffes and elephants in protected area" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">December 2018</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2018-12-reveal-forests-climate.html" target="_blank" rel="noopener">These nine measures reveal how forests are controlled by climate</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2017/forest.jpg" alt="Forest controlled by climate" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">July 2016</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2016-07-north-american-forests-climate.html" target="_blank" rel="noopener">North American forests unlikely to save us from climate change, study finds</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2016/4-northamerica.jpg" alt="North American forest tree rings" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">September 2014</div><h3 class="news-title"><span class="news-source">EurekAlert!</span><a href="https://www.eurekalert.org/news-releases/839438" target="_blank" rel="noopener">Meteorite that doomed the dinosaurs helped the forests bloom</a></h3></div><img src="https://mediasvc.eurekalert.org/Api/v1/Multimedia/d0d6ce6d-5e6c-42b6-a74a-be361f3b0ea7/Rendition/thumbnail/Content/Public" alt="Meteorite impact and forest recovery after K-Pg extinction" loading="lazy"></article>
    </div>
  </div>
</section>

<section class="news-theme">
  <div class="news-theme__head">
    <h2 id="scaling-ecology">Scaling &amp; Functional Ecology</h2>
    <p>Why bigger is more efficient - and how universal rules govern the organization of life across size, metabolism, and biome.</p>
  </div>
  <div class="news-theme__grid">
    <article class="news-feature">
      <img src="https://cdn.uanews.arizona.edu/s3fs-public/2025-11/Boojum-DS_webcrop.jpg" alt="Boojum tree" loading="lazy">
      <div class="news-feature__body">
        <div class="news-meta">November 2025</div>
        <h3 class="news-title"><span class="news-source">University of Arizona News</span><a href="https://news.arizona.edu/news/ecological-winners-why-some-species-dominate-planet" target="_blank" rel="noopener">Ecological winners: Why some species dominate the planet</a></h3>
      </div>
    </article>
    <div class="news-theme__cards">
      <article class="news-card"><div><div class="news-meta">October 2025</div><h3 class="news-title"><span class="news-source">Quanta Magazine</span><a href="https://www.quantamagazine.org/shark-data-suggests-animals-scale-like-geometric-objects-20251027/" target="_blank" rel="noopener">Shark data suggests animals scale like geometric objects</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a6/Whale_shark_Georgia_aquarium.jpg/480px-Whale_shark_Georgia_aquarium.jpg" alt="Whale shark — body scaling laws reveal geometric self-similarity in animal form across shark species" loading="lazy" onerror="this.closest('.news-card').style.gridTemplateColumns='1fr';this.style.display='none'"></article>
      <article class="news-card"><div><div class="news-meta">August 2022</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2022-08-bigger-animals-energy-efficient-centuries-old-biological.html" target="_blank" rel="noopener">Why are bigger animals more energy-efficient? A new answer to a centuries-old biological mystery</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2022/elephant-and-mouse.jpg" alt="Elephant and mouse" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">February 2020</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2020-02-giants-planet.html" target="_blank" rel="noopener">Save the giants: Megabiota are disproportionately important for biosphere functioning</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2019/animalmother.jpg" alt="Giant animals and trees" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">2015</div><h3 class="news-title"><span class="news-source">University of Arizona News</span><a href="https://news.arizona.edu/news/tropics-boreal-temperature-drives-ecosystem-functioning" target="_blank" rel="noopener">From the Tropics to the Boreal, Temperature Drives Ecosystem Functioning</a></h3></div><img src="https://cdn.uanews.arizona.edu/s3fs-public/story-images/barrocoloradoislandenquistbuzzardhenderson_0.jpg" alt="Barro Colorado Island research" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">July 2014</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2014-07-size-age-impact-productivity-climate.html" target="_blank" rel="noopener">Size and age of plants impact their productivity more than climate, study shows</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2014/sizeandageof.png" alt="Forest productivity and plant size" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">August 2013</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2013-08-tree-architecture-reveals-secrets-forest.html" target="_blank" rel="noopener">One tree's architecture reveals secrets of a forest, study finds</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2013/onetreesarch.jpg" alt="Researcher measuring tree in rainforest" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">January 1999</div><h3 class="news-title"><span class="news-source">New York Times</span><a href="https://www.nytimes.com/1999/01/12/science/of-mice-and-elephants-a-matter-of-scale.html" target="_blank" rel="noopener">Of Mice and Elephants: A Matter of Scale</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/37/African_Bush_Elephant.jpg/960px-African_Bush_Elephant.jpg" alt="African bush elephant — metabolic scaling across body size" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">2019</div><h3 class="news-title"><span class="news-source">Santa Fe Institute / Medium</span><a href="https://medium.com/sfi-30-foundations-frontiers/scaling-the-surprising-mathematics-of-life-and-civilization-49ee18640a8" target="_blank" rel="noopener">Scaling: The Surprising Mathematics of Life and Civilization</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Romanesco_Broccoli.jpg/960px-Romanesco_Broccoli.jpg" alt="Romanesco broccoli — natural fractal branching, a living example of biological scaling laws" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">November 2006</div><h3 class="news-title"><span class="news-source">Nature</span><a href="https://www.nature.com/articles/444272a" target="_blank" rel="noopener">Biology's big idea</a></h3></div><img src="https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2F444272a/MediaObjects/41586_2006_Article_BF444272a_Figa_HTML.jpg" alt="Metabolic scaling - biology's big idea" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">October 2011</div><h3 class="news-title"><span class="news-source">Wired</span><a href="https://www.wired.com/story/count-calories-with-kleiber/" target="_blank" rel="noopener">How to Work Out Any Animal's Daily Energy Requirement</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b7/Ruby-Throated_Hummingbird.jpg/960px-Ruby-Throated_Hummingbird.jpg" alt="Ruby-throated hummingbird — one of the highest metabolic rates of any vertebrate, central to Kleiber's law" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">October 2009</div><h3 class="news-title"><span class="news-source">Science</span><a href="https://www.science.org/doi/10.1126/science.326_33" target="_blank" rel="noopener">On the Origin of Ecological Structure</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/8e/Kelp-forest-Monterey.jpg/960px-Kelp-forest-Monterey.jpg" alt="Kelp forest, Monterey — a structured ecological community illustrating trophic layers and species interactions" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">October 2008</div><h3 class="news-title"><span class="news-source">Wired</span><a href="https://www.wired.com/2008/10/scientists-comp/" target="_blank" rel="noopener">Pound for Pound, All Life Uses Same Amount of Energy</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Balaenoptera_musculus.jpg/960px-Balaenoptera_musculus.jpg" alt="Blue whale — the largest animal on Earth shares the same mass-specific metabolic rate as a hummingbird or a mouse" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">February 2007</div><h3 class="news-title"><span class="news-source">Wired</span><a href="https://www.wired.com/2007/02/bigquestions/" target="_blank" rel="noopener">What We Don&#x27;t Know</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/Milky_Way_Night_Sky_Black_Rock_Desert_Nevada.jpg/960px-Milky_Way_Night_Sky_Black_Rock_Desert_Nevada.jpg" alt="Milky Way night sky — the great open questions at the frontier of biology and life" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">September 2001</div><h3 class="news-title"><span class="news-source">Nature</span><a href="https://www.nature.com/articles/35096683" target="_blank" rel="noopener">All creatures great and small</a></h3></div><img src="https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2F35096683/MediaObjects/41586_2001_Article_BF35096683_Figa_HTML.jpg" alt="All creatures great and small - metabolic scaling" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">September 2001</div><h3 class="news-title"><span class="news-source">Science</span><a href="https://www.science.org/doi/10.1126/science.293.5538.2191" target="_blank" rel="noopener">All Fired Up: A Universal Metabolic Rate</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Animal_mitochondrion_diagram_en.svg/960px-Animal_mitochondrion_diagram_en.svg.png" alt="Mitochondrion diagram — the organelle that powers universal metabolic rate across all animal life" loading="lazy"></article>
    </div>
  </div>
</section>

<section class="news-theme">
  <div class="news-theme__head">
    <h2 id="biodiversity-informatics">Biodiversity Informatics &amp; BIEN</h2>
    <p>Building the data infrastructure to track, model, and forecast plant life across the Americas and beyond.</p>
  </div>
  <div class="news-theme__grid">
    <article class="news-feature">
      <img src="https://scx2.b-cdn.net/gfx/news/hires/2022/tropical-forest.jpg" alt="Tropical forest" loading="lazy">
      <div class="news-feature__body">
        <div class="news-meta">March 2025</div>
        <h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2025-03-satellite-image-analysis-insight-functional.html" target="_blank" rel="noopener">Satellite image analysis provides insight into functional diversity of tropical forests</a></h3>
      </div>
    </article>
    <div class="news-theme__cards">
      <article class="news-card"><div><div class="news-meta">June 2020</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2020-06-pandemics-rapidly-reshape-evolutionary-ecological.html" target="_blank" rel="noopener">Pandemics rapidly reshape the evolutionary and ecological landscape</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/2020/pandemicsrap.jpg" alt="Pandemics and ecology" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">April 2020</div><h3 class="news-title"><span class="news-source">Time</span><a href="https://time.com/5817363/wildlife-habitats-disease-pandemics/" target="_blank" rel="noopener">Want to Stop the Next Pandemic? Protect Wildlife Habitats</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Pipistrellus_pipistrellus.jpg/960px-Pipistrellus_pipistrellus.jpg" alt="Common pipistrelle bat — a key wildlife reservoir for zoonotic viruses; protecting habitats reduces spillover risk" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">December 2019</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2019-12-scientists-air-based-chemistry-carbon-hyperdiverse.html" target="_blank" rel="noopener">Scientists use air-based maps of plant chemistry to improve carbon cycling models in hyperdiverse tropical forests</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2019/lookingattro.jpg" alt="Tropical forest plant chemistry remote sensing" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">2022</div><h3 class="news-title"><span class="news-source">The Hill / Yahoo News</span><a href="https://www.yahoo.com/news/local-trees-offer-potent-defense-151714213.html" target="_blank" rel="noopener">Local trees offer potent defense against invaders: study</a></h3></div><img src="https://s.yimg.com/os/en/the_hill_articles_341/9fcc4728c355c8ed941eb8ab3581f49f" alt="Trees" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">2018</div><h3 class="news-title"><span class="news-source">University of Arizona News</span><a href="https://news.arizona.edu/news/looking-tropical-forests-through-new-eyes" target="_blank" rel="noopener">Looking at Tropical Forests Through New Eyes</a></h3></div><img src="https://cdn.uanews.arizona.edu/s3fs-public/story-images/gao2-crop.jpg" alt="Tropical forest research" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">2015</div><h3 class="news-title"><span class="news-source">University of Arizona News</span><a href="https://news.arizona.edu/news/catalysts-change-theme-arizona-science-lecture-series" target="_blank" rel="noopener">'Catalysts of Change' is Theme of Arizona Science Lecture Series</a></h3></div><img src="https://cdn.uanews.arizona.edu/s3fs-public/story-images/centennial-crowd.jpg" alt="Arizona Science Lecture Series" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">June 2011</div><h3 class="news-title"><span class="news-source">Nature</span><a href="https://www.nature.com/articles/474263a" target="_blank" rel="noopener">Species spellchecker fixes plant glitches</a></h3></div><img src="https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2F474263a/MediaObjects/41586_2011_Article_BF474263a_Figb_HTML.jpg" alt="Species name spellchecker for plant taxonomy" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">June 2009</div><h3 class="news-title"><span class="news-source">Nature</span><a href="https://www.nature.com/articles/4591047a" target="_blank" rel="noopener">Cyberinfrastructure: Feed me data</a></h3></div><img src="https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2F4591047a/MediaObjects/41586_2009_Article_BF4591047a_Figc_HTML.jpg" alt="Cyberinfrastructure for plant biodiversity data" loading="lazy"></article>
    </div>
  </div>
</section>

<section class="news-theme">
  <div class="news-theme__head">
    <h2 id="science-culture">Science Culture &amp; Synthesis</h2>
    <p>On the future of interdisciplinary science - and the case for reconnecting ecology's empirical, theoretical, and informatics traditions.</p>
  </div>
  <div class="news-theme__grid">
    <article class="news-feature">
      <img src="https://lede-admin.nautil.us/wp-content/uploads/sites/70/sites/3/nautilus/ir0BTa2j-Gallagher_HERO.png" alt="Scientific transculturalism" loading="lazy">
      <div class="news-feature__body">
        <div class="news-meta">2024</div>
        <h3 class="news-title"><span class="news-source">Nautilus</span><a href="https://nautil.us/the-case-for-scientific-transculturalism-589255" target="_blank" rel="noopener">The Case for Scientific Transculturalism</a></h3>
      </div>
    </article>
    <div class="news-theme__cards">
      <article class="news-card"><div><div class="news-meta">2025</div><h3 class="news-title"><span class="news-source">National Academies of Sciences</span><a href="https://www.nationalacademies.org/projects/DELS-BEST-20-02/resources" target="_blank" rel="noopener">Research at Multiple Scales: A Vision for Continental Scale Biology</a></h3></div><img src="https://nap.nationalacademies.org/cover/27285/150dpi" alt="Research at Multiple Scales: A Vision for Continental Scale Biology — National Academies of Sciences publication cover" loading="lazy" onerror="this.closest('.news-card').style.gridTemplateColumns='1fr';this.style.display='none'"></article>
      <article class="news-card"><div><div class="news-meta">April 2024</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2024-04-biosphere-science-reconnect-scientific-cultures.html" target="_blank" rel="noopener">To accelerate biosphere science, researchers say reconnect three scientific cultures</a></h3></div><img src="https://scx2.b-cdn.net/gfx/news/hires/2024/to-accelerate-biospher.jpg" alt="Biosphere science" loading="lazy"></article>
      <article class="news-card"><div><div class="news-meta">July 2014</div><h3 class="news-title"><span class="news-source">Phys.org</span><a href="https://phys.org/news/2014-07-ecologists-efficient-theory.html" target="_blank" rel="noopener">Ecologists need &lsquo;efficient theory&rsquo; to make sense of all the data</a></h3></div><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Terrestrial_Ecoregions_of_the_World.jpg/960px-Terrestrial_Ecoregions_of_the_World.jpg" alt="WWF Terrestrial Ecoregions of the World — global biodiversity data demanding coherent ecological theory" loading="lazy"></article>
    </div>
  </div>
</section>
</div>

<script>
function initDisclosure() {
  // Remove any existing show-more buttons before re-initialising
  document.querySelectorAll('.news-show-more').forEach(function (b) { b.remove(); });

  document.querySelectorAll('.news-theme__cards').forEach(function (grid) {
    var cards = Array.from(grid.querySelectorAll('.news-card'));
    var limit = 6;

    // Reset all cards to visible first
    cards.forEach(function (c) { c.classList.remove('news-card--hidden'); });

    if (cards.length <= limit) return;

    // Hide cards beyond the limit
    cards.slice(limit).forEach(function (c) { c.classList.add('news-card--hidden'); });

    var hiddenCount = cards.length - limit;
    var sectionEl = grid.closest('.news-theme');
    var sectionTitle = sectionEl && sectionEl.querySelector('h2')
      ? sectionEl.querySelector('h2').textContent
      : 'this section';

    var btn = document.createElement('button');
    btn.className = 'news-show-more';
    btn.textContent = 'Show ' + hiddenCount + ' more';
    btn.setAttribute('aria-label', 'Show ' + hiddenCount + ' more stories in ' + sectionTitle);
    btn.addEventListener('click', function () {
      cards.forEach(function (c) { c.classList.remove('news-card--hidden'); });
      btn.remove();
    });
    // Insert after the grid container (outside both columns)
    var gridContainer = grid.closest('.news-theme__grid');
    if (gridContainer) gridContainer.after(btn);
  });
}

var shuffleStatusTimer = null;

function shuffleNewsSections() {
  var container = document.querySelector('.news-page');
  if (!container) return;

  var sections = Array.from(container.querySelectorAll(':scope > section.news-theme'));
  if (sections.length < 2) return;

  for (var i = sections.length - 1; i > 0; i--) {
    var j = Math.floor(Math.random() * (i + 1));
    var tmp = sections[i];
    sections[i] = sections[j];
    sections[j] = tmp;
  }

  sections.forEach(function (section) {
    container.appendChild(section);
  });

  // Re-run disclosure so buttons sit in the correct DOM position after reorder
  initDisclosure();

  // The shuffled sections sit below the fold, so move focus and the
  // viewport there and announce the result for screen-reader users
  var firstHeading = sections[0].querySelector('h2');
  var status = document.getElementById('news-shuffle-status');
  if (status && firstHeading) {
    if (shuffleStatusTimer) window.clearTimeout(shuffleStatusTimer);
    status.textContent = 'Sections shuffled. Now starting with ' + firstHeading.textContent + '.';
    // Empty the region afterwards so the next shuffle writes into a clean region
    shuffleStatusTimer = window.setTimeout(function () {
      status.textContent = '';
    }, 2000);
  }
  if (firstHeading) {
    firstHeading.setAttribute('tabindex', '-1');
    firstHeading.focus({ preventScroll: true });
  }
  var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  sections[0].scrollIntoView({ behavior: reduceMotion ? 'auto' : 'smooth', block: 'start' });
}

document.addEventListener('DOMContentLoaded', function () {
  // Keep source order on load (lead story first); shuffle only on button press
  initDisclosure();

  // Graceful fallback for any external image that fails to load
  document.querySelectorAll('.news-page img').forEach(function (img) {
    img.addEventListener('error', function () {
      var card = this.closest('.news-card');
      if (card) card.style.gridTemplateColumns = '1fr';
      this.style.display = 'none';
    });
  });
});
</script>
