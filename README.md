# Who Settled Europe?

An animated map of how hunter-gatherers, farmers from Anatolia, and herders from the steppe moved and mixed across Europe from before 6500 BCE to 1000 BCE, built from ancient DNA. Students predict how long farming took to reach Britain, then step through time 500 years at a time and watch newcomers travel on foot or by boat and become part of each region’s gene pool. By Gwen Sharp.

**Live site:** https://gsharpokie.github.io/ancienteurope/

## What it does

- **A prediction:** farmers reached the Balkans by about 6500 BCE. How long until their descendants reached Britain?
- **The map.** Nine regions, each a gene pool of 10 tiles. Each tile stands for 10% of the ancestry of everyone living there (not 10% of the people). At the start, hunter-gatherers with spears stroll near their regions. “Next 500 years” sends newcomers across the map: farmers carry wheat, and steppe herders bring a cow. When they arrive, they become tiles. Back and a slider move through 12 periods. Selecting a region shows its percentages and how many people were tested, and a table lists every region.
- **Which came first?** Students guess when four things became common in Europe: the blue-eye gene variant, the main light-skin variant, using milk from animals, and adults being able to digest milk.
- **Watch them spread:** bars showing how often each gene variant turns up in ancient DNA from across Europe over time.
- **What this can’t show,** things to ponder, all the numbers, sources, and accessibility information (closed until opened).

Nothing a student enters is saved or sent anywhere.

## For instructors

- Have students make their prediction individually, then compare in pairs before they watch.
- The “Things to ponder” questions work well for a short written reflection or small-group discussion. They cover why farming and steppe ancestry spread at such different speeds, who counts as a region’s “original” people, whether a way of life spreads by people moving or by ideas spreading, and sorting people into races by traits.
- Link to `https://gsharpokie.github.io/ancienteurope/#map` to skip the prediction (for example, on a projector).
- A companion page, [Who Were the Ancient Britons?](https://gsharpokie.github.io/ancientbritons/), zooms in on one island.

## How the numbers were made

**The map’s ancestry percentages are my own estimates, not a published analysis.** I calculated them from the Allen Ancient DNA Resource (AADR), version 66.p1, 1240K data set: 4,486 people dated between 12,000 and 1000 BCE in one of the nine regions, with a passing quality rating. For each region and 500-year period, the calculation compares the group’s DNA with reference groups (hunter-gatherers from western Europe and from Russia, early farmers from northwestern Anatolia, and Yamnaya herders), using 13 distant populations as yardsticks. It is a simplified version of a standard method (qpAdm).

I checked the results against published estimates for Britain and Germany. In Britain, steppe ancestry matched within 1 to 2 points, and the hunter-gatherer/farmer split within about 4 points. For Corded Ware burials in Germany, steppe ancestry came out at 70%, compared with about 75% published (Haak et al. 2015). The other regions have no published figures in this form to check against. The page’s “All the numbers” section and method note give the details, the region definitions, and the rules for when a region gets a new estimate.

The gene-variant bars are the share of tested people whose sampled DNA carried each variant, also calculated from the AADR and checked against published frequencies (Mathieson et al. 2015; Patterson et al. 2022). A bar counts people carrying at least one copy, which isn’t the same as the share who had the trait.

The routes newcomers take on the map are a display rule (they set out from the nearest region that already had their ancestry), not a claim about real routes. The page says so.

## Updating the page

The data are built into `index.html` as a JavaScript object near the start of the `<script>` section (`const E =`), so changing the map’s numbers means recalculating them. Most text, including the captions for each period (`const STORY = [`), “What this can’t show,” the discussion questions, and the sources, can be edited directly on GitHub with the pencil icon.

## Turning on the site (one time)

Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and select **Save**. Keep Issues turned on so the correction and accessibility links work.

## Sources

Brace, Selina, et al. 2019. “Ancient Genomes Indicate Population Replacement in Early Neolithic Britain.” *Nature Ecology & Evolution* 3(5):765–771. Evershed, Richard P., et al. 2022. “Dairying, Diseases and the Evolution of Lactase Persistence in Europe.” *Nature* 608(7922):336–345. Furholt, Martin. 2018. “Massive Migrations? The Impact of Recent aDNA Studies on Our View of Third Millennium Europe.” *European Journal of Archaeology* 21(2):159–191. Haak, Wolfgang, et al. 2015. “Massive Migration from the Steppe Was a Source for Indo-European Languages in Europe.” *Nature* 522(7555):207–211. Heyd, Volker. 2017. “Kossinna’s Smile.” *Antiquity* 91(356):348–359. Lazaridis, Iosif, et al. 2014. “Ancient Human Genomes Suggest Three Ancestral Populations for Present-Day Europeans.” *Nature* 513(7518):409–413. Lazaridis, Iosif, et al. 2025. “The Genetic Origin of the Indo-Europeans.” *Nature* 639(8053):132–142. Mallick, Swapan, et al. 2024. “The Allen Ancient DNA Resource (AADR): A Curated Compendium of Ancient Human Genomes.” *Scientific Data* 11(1):182. Mallick, Swapan and David Reich. 2026. “The Allen Ancient DNA Resource (AADR),” version 66.p1. Harvard Dataverse. Mathieson, Iain, et al. 2015. “Genome-Wide Patterns of Selection in 230 Ancient Eurasians.” *Nature* 528(7583):499–503. Patterson, Nick, et al. 2022. “Large-Scale Migration into Britain during the Middle to Late Bronze Age.” *Nature* 601(7894):588–594. Links are on the page.

Map outlines: Natural Earth (public domain), via world-atlas.

## Accessibility

This site aims to meet [WCAG 2.1](https://www.w3.org/TR/WCAG21/) Level AA, so it works for people who use screen readers, keyboards, or screen magnification.

- All buttons, sliders, and links can be reached and used with a keyboard, and show a visible outline when selected.
- The map has a text equivalent: each region is a button that reads out its mix, and “All the regions for this period” opens a table of every region’s numbers.
- The DNA bars show their percentages as text, and “All the numbers” opens a table of every period.
- The travel animation is skipped for anyone whose device is set to reduce motion.
- Each kind of ancestry has its own shape as well as its own color, so color isn’t the only way to tell them apart.
- Text meets WCAG AA color contrast standards in both light and dark mode.
- The page fits narrow phone screens without sideways scrolling.

I checked it in November 2026 with automated accessibility testing (axe-core) plus keyboard and small-screen checks. It hasn’t yet been tested by people who use screen readers every day, so there may be problems I haven’t caught. If something doesn’t work for you, please [let me know](https://github.com/gsharpokie/ancienteurope/issues/new).

The same information is on the page itself, under **Accessibility information** at the bottom.

## Author

Created by Gwen Sharp ([@gsharpokie](https://x.com/gsharpokie)).

## License

© 2026 Gwen Sharp. Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): you may share and adapt it for noncommercial purposes with credit. See [LICENSE](LICENSE).
