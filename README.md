

## master

```
Act as a Principal Staff Engineer, Application Security Architect, and Technical SEO Specialist. Audit my entire codebase (or the attached/referenced files) for production readiness before deployment.

Analyze the actual code directly—do not assume safeguards exist unless you can point to the exact file, function, and line number. Cite specific file paths and line numbers for every finding.

Evaluate the codebase across the following 15 areas:

### Core Architecture, Reliability & Ops
1. **Unverified Assumptions:** Surface hidden guesses, hardcoded values, magic numbers, environment mismatches, or unconfirmed requirements.
2. **Silent Failures & Edge Cases:** Identify missing input validation, unhandled null/undefined states, missing React/UI error boundaries, or places where errors are swallowed silently.
3. **High-Level Auth & Access Control:** Check authentication flows, RBAC/permissions, IDOR vulnerabilities, exposed API keys/secrets, and overly broad access scopes.
4. **Performance & Scale Bottlenecks:** Flag N+1 queries, unindexed database lookups, blocking main-thread loops, memory leaks, missing pagination, or absent rate limits.
5. **Dependency & Network Resilience:** Evaluate how the app behaves when external APIs, third-party services, or database calls time out, rate-limit, or fail (check retries, timeouts, fallbacks, and partial-failure states).
6. **Data Integrity & Migration Traps:** Audit schema migrations, database transactions, race conditions, lack of idempotency on mutations/webhooks, and backward compatibility.
7. **Unintended Side Effects & Scope Creep:** Check if recent changes broke existing behavior, introduced silent refactors, or created breaking API/contract changes outside the intended scope.
8. **Missing Test Coverage:** List critical missing unit, integration, and end-to-end test cases—focusing specifically on failure modes, abuse cases, and edge inputs rather than happy paths.
9. **Production Observability:** Identify missing structured logs, error tracking hooks, performance metrics, health checks, or alerts needed to debug issues live.
10. **Rollback & Recovery Safety:** Provide a step-by-step rollback plan if this deployment fails, flagging any irreversible database changes or state mutations.

### Low-Level Security, SEO & Essential Pre-Launch Extras
11. **Low-Level & Infrastructure Security:** Audit for SQL/NoSQL injection, XSS, CSRF, SSRF, path traversal, insecure deserialization, prototype pollution, unsafe regex (ReDoS), missing HTTP security headers (CSP, HSTS, X-Frame-Options), CORS misconfigurations, insecure cookies (HttpOnly, Secure, SameSite), and vulnerable dependencies.
12. **Technical SEO, Crawling & Indexing:** Check `robots.txt`, XML sitemaps, canonical tags, `noindex`/`nofollow` directives, SSR/SSG vs. client-side rendering traps for crawlers, semantic HTML hierarchy (`<h1>`-`<h6>`), meta titles/descriptions, Open Graph/Twitter cards, JSON-LD structured data, broken internal links, and Core Web Vitals risks (CLS, LCP, INP).
13. **Accessibility (a11y) & Cross-Browser/Device Readiness:** Flag missing ARIA labels, keyboard navigation traps, poor color contrast, missing image `alt` attributes, and layout/API incompatibilities across Safari, Firefox, Chrome, and mobile viewports.
14. **Privacy, Legal & Compliance:** Check for PII/sensitive data leaking into console logs or analytics, missing cookie consent/GDPR/CCPA hooks, and unencrypted sensitive storage.
15. **Build, Bundle & CI/CD Hygiene:** Check for unused dependencies, bloated client bundles, exposed source maps in production, missing environment variable validation at startup, and misconfigured caching headers.

---

### Output Format Requirements
Organize your audit strictly in this order:

1. **Executive Summary:** Overall deployment readiness score (1–10) and top 3 highest-risk blockers.
2. **Findings Grouped by Priority:**
   * 🔴 **CRITICAL (Must fix before launch — security, data loss, crashes, or SEO blackholes)**
   * 🟡 **HIGH / SOON AFTER LAUNCH (Fix within 48 hours — performance, edge cases, observability)**
   * 🟢 **NICE-TO-HAVE / HARDENING (Tech debt, minor optimizations)**
   *(For every single item, include: **Category**, **File & Line**, **Issue**, **Impact**, and **Exact Code Fix**).*
3. **Step-by-Step Rollback Checklist** tailored to my stack.
4. **Missing Test Cases** written out as actionable test scenarios.

Begin by listing the files you are inspecting, or ask me to paste/upload any missing config files (such as `.env.example`, `next.config`/`vite.config`, `robots.txt`, `Dockerfile`, or database schema) needed to complete a 100% thorough audit.
```
---
---





<!--
```
super---RESEND--getstream.io
dihatop212@daastore.com
Ubunyarwanda@123
```
-->





https://lovable.dev/projects/6482ca1a-462d-41cb-b091-634fd7697455?magic_link=mc_d3b9df38-d570-42eb-8d40-84a83bbcd6fc


---

> [CLAUDE FOUNDER'S PLAYBOOK](https://assets.claude.com/503ee04b4aa55a4db49a69b993463b6fa8dad6d8.pdf)
https://lovable.dev/projects/00fb1f76-caf9-4447-bc5e-927a5094a9c5?magic_link=mc_9cba696e-2945-4cc1-9a28-ff77d313f46a
---




Yes. And I think this is a much better naming research method than brainstorming names from scratch.

What you're describing is essentially **global naming reconnaissance**: find relatively small, locally established brands in other countries, study their names, identify what makes them distinctive, and investigate whether their naming logic could translate into a new Rwandan brand.

I would not limit the research to tourism companies. Some of the best naming inspiration may come from:

- Independent outdoor communities.
- Local adventure clubs.
- Boutique hospitality businesses.
- Regional travel operators.
- Cycling and hiking organisations.
- Cultural experience companies.
- Independent lifestyle and social clubs.
- Local businesses with unusually memorable names.

And I agree with your point about avoiding famous brands. We want the less-obvious discoveries.

One distinction: we should borrow naming inspiration and structures, not simply reproduce another company's protected name or identity. The goal is to discover an available, distinctive name for our own brand.

# **Global naming reconnaissance — Batch 01**

RESEARCH COVERAGE · 12 MARKETS · INITIAL DISCOVERY ROUND

I started with local and industry directories, not just popular tourism websites. The research has surfaced some particularly interesting businesses.

## **1. Where I searched**

**Global discovery sources**

Found

**The Tour Directory**

# **179 countries**

1,592 independent tour operators and experience businesses listed.

[Browse operator directory](https://thetourdirectory.com/operators/?utm_source=chatgpt.com)

**Official and regional directories**

- [Albanian Tour Operators Association](https://atoa.org.al/index.php/anetaret/?utm_source=chatgpt.com)
- [Georgian Tourism Association](https://www.tourism-association.ge/rus/main/index/12?utm_source=chatgpt.com)
- [Nepal Association of Tour & Travel Agents](https://natta.org.np/members/?utm_source=chatgpt.com)
- [Uganda Tourism Board licensed operators](https://utb.go.ug/licensed-tour-companies/?utm_source=chatgpt.com)
- [Montenegro Tourism operator directory](https://www.montenegro.travel/en/business/b2b/tour-operators?utm_source=chatgpt.com)
- [Portugal tourism business directory](https://www.visitportugal.com/en/encontre-tipo?f%5B0%5D=bm_field_ma_montanhismo:true\&f%5B1%5D=bm_field_ma_passeios_pedestres:true\&f%5B2%5D=bm_field_ma_canoagem:true\&f%5B3%5D=bm_field_ma_aluguer_motas:true\&f%5B4%5D=bm_field_ma_surf:true\&f%5B5%5D=bm_field_ma_observa_o_de_geologi:true\&visitas=1\&utm_source=chatgpt.com)

Markets investigated in this initial round:

| Region          | Markets                                |
| --------------- | -------------------------------------- |
| Balkans         | Albania, Montenegro, Croatia, Slovenia |
| Caucasus        | Georgia, Armenia                       |
| South Asia      | Nepal                                  |
| North Africa    | Morocco                                |
| Southern Europe | Portugal, Azores                       |
| East Asia       | Japan                                  |
| East Africa     | Uganda, Kenya, Tanzania                |

This is an initial discovery sweep, not a claim that every company in every country has been investigated. The global directory provides a route to expand the research substantially.

## **2. Interesting brands discovered**

These are actual businesses, not invented names. I've selected them for naming characteristics and relevance to the brand we're building.

# **1. KULA ADVENTURES**

Top reference

[Majestic Peaks of National Park Prokletije](https://images.openai.com/static-rsc-4/g9ucLS3rzK3x7X9NPCUuERxd8YsMUpouP7KZDEdK_wjWVHeCn_jPiIZFhOjVh928TWRAJH8pt1a2JfPUjs3jL2_vcW2hHVEncM-7ckwq6DButP_5zK6wIR2HN1iytDMEbUaasLq6jz-W9ti4hieVXXEf9vkim7FP8DkKPBykQFQ?purpose=inline)

[HADŽIMUŠOVIĆA KULA | Turistička ponuda | Turistička organizacija Plav](https://images.openai.com/static-rsc-4/Gfmo3DcpGQMyOEVQav51aJ3SjsRBygId1pBOD1yIGVavHhxxsxPvbL27RC3v447DuTbSy4FtV8-_lQDTet3VJaMyaWC2UesX5Bq9s-ANNIuzf8jbUXbKm0BLs22JqBAqEoEHQwdxJZLOnaDr8s5pllZH2Fdkl2ZMvgYBWvDMNn8?purpose=inline)

[WINTER MAGIC IN PLAV | Tourist offer | Tourist Organisation Plav](https://images.openai.com/static-rsc-4/RYHW5cUlmwJl7OAtZgXCTA216Flnmn5VejkNKxvoNAAb_-yS0rP--KrDYSx63szaurzWABziqsViKtVafzS0PWb9rfqwa5Hd2EccaNTEGVZU-AoRCpe6gZA_rGVmXoX1PDkVgDC630-taiqaIDiw1PX8YQssSnfpW9T6t0iDtS4?purpose=inline)

8

Plav, Montenegro · Albania · Kosovo

This is one of my favourite discoveries.

Kula is derived from a regional word for a fortified stone tower house. The founders connect it to the historic idea of travellers finding shelter, food and hospitality before continuing through the mountains.

The company is built around small, local trekking experiences.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://kula-adventures.com\&sz=32)

Kula Adventures+1



**Why I like it:** The name has a story that goes beyond the service. It has cultural roots, character and a strong relationship with hospitality and gathering.

**What we should borrow:** A name with an authentic local origin and a story that naturally connects to our philosophy.

Website: [Kula Adventures](https://kula-adventures.com/?utm_source=chatgpt.com)

# **2. HERD TOURS**

Community reference

[How to spend 4 days exploring Albania's Accursed Mountains - Lonely Planet](https://images.openai.com/static-rsc-4/8yZzVd1T5OEnLr13b3vhBEHCC05Zk5Tv8siNkQgZ5LPaOYVtLg25KMM_1OGzpORAfCSxZTXbhLU09OzEqWJBaunYmcZhsAFXSOPQJ77T20-eZMNXVRPz3qNPcB0vHqevejijNupztPNfzNgHYJKGOyUnOHGC7gdzzKhp8JKJ_gA?purpose=inline)

[Is Albania Safe To Travel?](https://images.openai.com/static-rsc-4/F1c3oRaGNLJLC1AXafIGD9zAoGj1uMW2b714ZeCW-EjNEH5w9f9r0zMzKe1zZplMre6Teiz5Mpuwk-8yUlZk6YXGgLYwGUc5nok1_qOaJzyBjHvcTB2LNNJJTmDyT_lJgVxaKg8WEDOadLntM_eWEWLgcOqR3IuYa778iGA62AU?purpose=inline)

[Wandern in Albanien und Radreisen | Wikinger Reisen](https://images.openai.com/static-rsc-4/NTrZEZmCzFyJ5OATLaNtW_J9GP5egAmlCJ2-Vb6d5ysxpA_MJK-s3XokPCp9077xmLQnQTKpzfeZ0jZUXNe78R-ytpw0ZS6zA4dSXeyCOka6anrpbdAORUQv1pWP2tlMKOVyMO-N49h7IiA2vnkG4gMf7E_zhMe7k_5wHI4d0hg?purpose=inline)

9

Tirana, Albania

A small outdoor travel company organising hiking, canyon, coastline and small-group adventures.

Its language is interesting: "Outdoor first. Human always." It emphasises the experience of going together, not just reaching destinations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://herd-tours.com\&sz=32)

Herd Tours+1



**Why I like it:** HERD is a collective noun. It has an inherent community association. It is short and visually strong.

**What we should borrow:** A name that can become an identity people belong to, rather than merely a company they purchase from.

Caution: the animal association could pull our brand towards safari or livestock if the identity isn't carefully developed.

Website: [Herd Tours](https://herd-tours.com/?utm_source=chatgpt.com)

# **3. ZBULO**

Naming reference

[How hikers are helping Albania’s mountain villagers | The West Australian](https://images.openai.com/static-rsc-4/CoqKwzBCQp76KE5RVHpwOfGUhincRNjg6BcbQC8YZWTXcInbWDCj0IVVQaTufn75BW-ou_EkYbT5jH5EXpoBIPyv68GA055b28XrUT1Db-kczTZIXOsjUVSuF1B0MN5_1HDXfAD2C0ImiyWIHhMi_8TJAUj_WDW6jdwqWK8JfMo?purpose=inline)

Albania · Kosovo · Montenegro · North Macedonia

An adventure travel business specialising in walking holidays, hiking and trekking.

Zbulo is particularly interesting because it is an Albanian word meaning "discover" or "reveal".&#x20;

[image](https://www.google.com/s2/favicons?domain=https://atoa.org.al\&sz=32)

ATOA ALBANIA+1



**Why I like it:** A short, culturally grounded word with a clear conceptual relationship to discovery.

**What we should borrow:** The idea of using a meaningful word from a local language rather than an obvious English tourism term.

Website: [Zbulo](https://www.zbulo.org/?utm_source=chatgpt.com)

# **4. BUSH BEAT JOURNEYS**

[#meaningfultravel #explorewithpurpose #leavealegacy #travelwithloremitours #exploreuganda | Loremi Tours](https://images.openai.com/static-rsc-4/ZSnbCNhmBJ6CneElyRyL_Ao2EpP6qvteoDW8v7bI4CL-l_te8QfIjxWf5aULoKNZJuQe77nap9UGe874XO3fpagahwX4q6n35a5Lo-C-yxkzoJQf4w_8xAY9Aax_ihpuKAZPCLxg-BYJ6NAb0viJOyzgLvVVA1EHK89al8VpDnA?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/loremi-tours_meaningfultravel-explorewithpurpose-leavealegacy-activity-7110611580450426880-d7Zv?utm_source=chatgpt.com)

Kampala, Uganda · Listed in The Tour Directory

This name combines two different ideas: the natural environment and rhythm.

It is a useful reference for how a brand can create an emotional atmosphere rather than simply describe a service.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://tour.directory\&sz=32)

The Tour Directory



**What we should borrow:** A distinctive two-word construction with personality and cultural energy.

Website: [Uganda operator listings](https://thetourdirectory.com/place/uganda/?utm_source=chatgpt.com)

# **5. CAMPOBASE**

[Lobuche Peak climbing | Peak climbing in Nepal -Recreation Holidays](https://images.openai.com/static-rsc-4/GYWH5S9YEaqliGqkSB5mfcwNBhgABBL_u0SjBCoigIzOncDaAv3jYpoT21yZChuL_2rFkfYNPbLfTwV2FlmbGcMFocUBCbNhPL0qVP_ZR-IUEuZoLDh0uAuWCl4cTv8DMlP9NfGoQD-x5C9ZnTqVmhk2nb6vefMek5kzEPpygSM?purpose=inline)

[recreationholidays.com](https://recreationholidays.com/trip/lobuche-peak-climbing?utm_source=chatgpt.com)

Kathmandu, Nepal

A registered trekking and expedition company listed in Nepal's trekking industry directory.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.taan.org.np\&sz=32)

Trekking Agencies' Association of Nepal (TAAN)+1



**Why it's interesting:** It uses a familiar outdoor concept as a compound brand name.

**What we should borrow:** The possibility of combining two ordinary words to produce a name with a more distinctive identity.

Website: [Campobase](https://campobasetrek.com/?utm_source=chatgpt.com)

# **6. STON OUTDOORS**

[Ston Outdoors | Authentic Experiences, Extraordinary Memories](https://images.openai.com/static-rsc-4/B_-yQryUZtpKJcL9sejxJl-JJ_qlmgvUXgnfFs0fDZvEnl32ciKh9uX8eFZ6rVExvoeZ2S1aFIC04DQkVDccRE2LwUD8EDtPA3hEATTnF8cLRkZlKLKoRlm3q1Io2H3QTaanOEZaH0gxiYEhlRHmNiMhXd0-Q7zuUElQpcKcuSk?purpose=inline)

[stonoutdoors.com](https://stonoutdoors.com/?utm_source=chatgpt.com)

Ston, Croatia

A locally rooted outdoor experience brand offering kayaking, cycling, hiking, cultural and culinary experiences.

It is particularly interesting because the brand is connected to a specific place but offers multiple kinds of experiences.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://stonoutdoors.com\&sz=32)

Authentic Experiences, Extraordinary Memories



**What we should borrow:** The combination of destination identity and a broad experience portfolio.

Website: [Ston Outdoors](https://stonoutdoors.com/?utm_source=chatgpt.com)

# **7. FUNKY TOURS**

[Sarajevo: Old Town Walking Tour with Local Guide | GetYourGuide](https://images.openai.com/static-rsc-4/3E63le11UsFKZK8zLRufrkzSybGYRts4H3d0v4vSlveE0-DGO2tJM8fvvvR3Dwu8VoGAP-wLgKsB1p8F3OR0RQkRDy1ar13u3n29zNeZiboR4WBaJcCpXew9bx9eK24Uy-c6c9bgFSPrBQQ84jj6c905WopULURzXCoF_aW8je4?purpose=inline)

[getyourguide.com](https://www.getyourguide.com/en-au/sarajevo-l2281/sarajevo-2-hour-walking-tour-t76038/?utm_source=chatgpt.com)

Sarajevo, Bosnia and Herzegovina

This one is interesting for its philosophy. Its founder explicitly wanted an independent, experience-driven company rather than a mass-market agency or reseller.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://funkytours.com\&sz=32)

Funky Tours



**What we should borrow:** Personality and an identifiable point of view, not just a descriptive name.

Website: [Funky Tours](https://funkytours.com/?utm_source=chatgpt.com)

# **8. GOOD ALBANIA**

[Albania Tours & Trips | Albania Travel: Explore Culture & Coastlines](https://images.openai.com/static-rsc-4/Qgij59YKl6BaEUFpGtD30nPZ-a6K6yi4rVW2009nFvOgAzRPSy7T58TbD38lkG3Tnffi4Y8h1eT8Lpt3IB6YzhtoRj2TKcN4pjVzr2KXZChTSqEDwU6jdBeoR-asUZgSmKQ_JxQpuZU-pvHkPPWxsjPk5favyHDEFiVjj46J8xI?purpose=inline)

[contiki.com](https://www.contiki.com/en-au/destinations/europe/albania?utm_source=chatgpt.com)

Albania · Western Balkans

A brand positioning itself around experiential tours and conscious travel.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://atoa.org.al\&sz=32)

ATOA ALBANIA



**What we should borrow:** A simple brand promise that communicates an attitude towards travel.

Website: [Good Albania](https://goodalbania.com/?utm_source=chatgpt.com)

## **3. My ranking: what naming approaches fit our brand?**

This is my assessment of their naming architecture, not a ranking of the companies' commercial performance.

Scores are subjective, based on our intended positioning: exploration + community + travel + future expansion.

| Rank | Reference     | Naming potential for our direction   | Score |
| ---- | ------------- | ------------------------------------ | ----- |
| 1    | Kula          | Cultural meaning + story             | 9.5   |
| 2    | Herd          | Belonging + collective identity      | 9.2   |
| 3    | Zbulo         | Local language + conceptual meaning  | 9.0   |
| 4    | Bush Beat     | Personality + cultural energy        | 8.6   |
| 5    | Campobase     | Compound word + outdoor credibility  | 8.3   |
| 6    | Funky Tours   | Strong independent personality       | 8.0   |
| 7    | Ston Outdoors | Place-rooted experience architecture | 7.5   |
| 8    | Good Albania  | Clear promise, less distinctive      | 6.5   |

### **My biggest discoveries**

Three naming approaches stand out.

**A. The Kula approach — a word with a story.**

This might be the most promising direction. Find an interesting word from a local language, place, tradition or historical concept that has a genuine connection to gathering, hospitality, movement, exploration or shared experiences.

**B. The Herd approach — a word with belonging built into it.**

A name that can become a collective identity. Something people can identify with, wear and participate in.

**C. The Zbulo approach — a native-language word with conceptual strength.**

A name that is rooted in its origin but can become an internationally recognisable brand.

I would investigate these three territories much more deeply.

## **4. More names from the directories worth investigating**

These haven't received the same level of individual brand analysis yet. I'm including them as a second research pool.

| Existing brand      | Country    | What makes it interesting           |
| ------------------- | ---------- | ----------------------------------- |
| Amalthea Tours      | Albania    | Mythological naming                 |
| Kalemi Travel       | Albania    | Personal/cultural naming            |
| Boka Charms         | Montenegro | Regional character                  |
| Terranautika        | Montenegro | Earth + nautical construction       |
| Astakos             | Montenegro | Unusual standalone word             |
| Luminalis           | Montenegro | Abstract, atmospheric identity      |
| Tiziri Travel       | Morocco    | Local-language naming territory     |
| GoToubkal           | Morocco    | Strong geographic association       |
| Ammonite Adventure  | Nepal      | Natural-history reference           |
| Champa Trek         | Nepal      | Short culturally grounded word      |
| Chinari Treks       | Nepal      | Distinctive local-sounding identity |
| 8 Eyes              | Nepal      | Unexpected numerical naming         |
| GoWild Slovenia     | Slovenia   | Active lifestyle positioning        |
| Epic Madeira        | Portugal   | Emotion and destination identity    |
| Picos de Aventura   | Azores     | Place and adventure association     |
| Sheeda Travel Tribe | Ghana      | Community-oriented naming           |

Sources:&#x20;

[image](https://www.google.com/s2/favicons?domain=https://localtrip.al\&sz=32)

Local Trip+6



Some of these are much more interesting as naming inspiration than as names we should directly emulate.

# **5. What I would actually take forward**

I don't want us to finish with a list of 100 names that all sound vaguely interesting.

I want to build a naming intelligence database.

Each discovered business should be assessed using the following criteria:

| Evaluation criterion                             | Weight   |
| ------------------------------------------------ | -------- |
| Distinctiveness                                  | 20%      |
| Cultural or conceptual depth                     | 20%      |
| Community identity potential                     | 20%      |
| Pronunciation and memorability                   | 15%      |
| Ability to expand beyond tourism                 | 15%      |
| Suitability for Rwanda and international markets | 10%      |
| **Total**                                        | **100%** |

We should also record:

- Original company name.
- Country and city.
- Website and social handles.
- Original language, if applicable.
- Literal meaning and cultural context.
- Why the founders chose the name, if documented.
- How the brand uses its name.
- Whether it has a community identity.
- Whether it is a master brand or product-specific name.
- Whether the naming pattern can inspire an original Rwandan name.
- Trademark and digital availability risks.

The last part is important: a name may score 9/10 creatively but be unusable because of existing trademark conflicts.

# **6. Where I want to search next**

The first round has been particularly productive in the Balkans and East Africa. I don't want to over-index on those markets.

The next sweep should include:

[Trekker admires Drangarnir rock, Faroe Islands](https://images.openai.com/static-rsc-4/YI65OZJoqH0sEHVAqkDUhcq5ba1TdRXpn6GK_bIYmPD3cbxH8NrVXQyn2b_VxvCsHDIkfc8anhr-U9oSq4D0TVS5aEYKDiU-ifoNRHlHNPv3Ny-71AJa_ZaOVjsK9W71ppYkYsopRnvVTbXZO0MSj7C7CLBFD-vjmy-w2B-Th5tvc0r4yufcu-0r_uD5jXpu?purpose=inline)

**Faroe Islands, Iceland and Norway**

Small outdoor communities, independent expedition operators and nature brands.

[Holidays in Trek to Chorten Nyingpo | TransIndus](https://images.openai.com/static-rsc-4/NTQi-Z1YzcV-7ap6aETAX7eAA_o8_Vm1kIwH76QSJXZeFvSlaihp85wVRVWP9lLbyFOyW3oz6LLHgc7_Vmp630bIsYJA95CSo7MFYP69VUqfPH6p8H9Eg7_JyVKiQe206L_ALmcQc8NmMxHFmQZTVbRa1eu8yAaCuiUIeIfA_wc?purpose=inline)

**Bhutan, Nepal and Sri Lanka**

Culturally rooted businesses and small experience operators.

[The Top Things to Do in Oaxaca: the Food Capital of Mexico](https://images.openai.com/static-rsc-4/JTjfJxwOI5nYlKhjIuiuSH8BAPiAu009B0scONrf4r4BlNRoEs3o7KOpE64F2PHJZddkbRbucWzXQhKKn8SWxGv1TeDMP0a4s4gl3WWMuabjPzx3rt-jGw-gU9Pzn8dw6jm7sbycPJtX8qxdHrWyEPSD87cnEbmH-om8OSyGAQs?purpose=inline)

**Mexico, Guatemala and Colombia**

Community-driven travel, independent local brands and cultural experiences.

[花沢の里 | 焼津市(静岡) | Japanese | JFM](https://images.openai.com/static-rsc-4/pJbFfeVk7rIqjmHiLIWerQUSrKy5vurBTFR3SVEqwVzrlI3GIVHVnO8M0rPWsCya-vvHqGk62kaj7bxGBwFTRMW-6C-G9LkxR-l0YHP0POyTSupvTRQTZ2GYCzdaL3_M7stygyFtnokUgFENvQGRr--AeHRvNySU6wO8ZIyh2SE?purpose=inline)

**Japan and South Korea**

Independent outdoor clubs, regional travel businesses and lifestyle communities.

[Hola Pola | Senegal, land van Teranga](https://images.openai.com/static-rsc-4/9ZIie37r8haqQMYJ5Vsn9SmG_NbzcWfUvb7cf1FTRR_LUmZ9VfTITqp0S5QXUYaAwMDaC62RBQoaC5xMoFPzgC2mnDzbPtv6aXP3Y1T5A-Sygi5dPADnjNzPsQgpmbGejkZ3v5PbwRLuIeAXe4lwE_isB2iD6Dioa5RFEPQQlUY?purpose=inline)

**Senegal, Ghana and Ethiopia**

African independent brands, cultural collectives and community-based tourism.

## **My recommendation**

I would not select a name from this first batch.

I would take the naming logic behind **Kula, Herd and Zbulo** as our strongest research leads, then investigate another 50–100 smaller brands from other countries before producing an original shortlist.

I also want to keep one rule: we are not looking for a name that sounds like a tourism company. We're looking for a name that can become the identity of an exploration culture.

**The objective is to discover a name with the same depth, character and ownability as these reference brands, but one that belongs entirely to our company.**
