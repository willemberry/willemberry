[![Willem G. Berry · Software, private markets and history · Penn CS and UC Berkeley](banner.png)](https://willemberry.github.io/willemberry-ui.github.io/)

<p align="center">
  <a href="https://willemberry.github.io/willemberry-ui.github.io/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://willemberry.github.io/willemberry-ui.github.io/#work"><strong>Interactive demo</strong></a> &nbsp; · &nbsp;
  <a href="https://willemberry.github.io/willemberry-ui.github.io/#history"><strong>Research</strong></a>
</p>

I studied at UC Berkeley and worked in investment banking in London and New York. Now I’m pursuing computer science at Penn. One question connects my work across those fields. **Who gets a closer look, and why?**

## [MandateOS](https://github.com/willemberry/MandateOS)

I built MandateOS to help fund managers decide which investors to call first. The matching model shows how strategy, sectors, geography and check size contribute to each score.

[![Live build and test status](https://github.com/willemberry/MandateOS/actions/workflows/check.yml/badge.svg)](https://github.com/willemberry/MandateOS/actions/workflows/check.yml) &nbsp; [Scoring engine](https://github.com/willemberry/MandateOS/blob/main/src/lib/fitEngine.js) · [Regression tests](https://github.com/willemberry/MandateOS/blob/main/src/lib/fitEngine.test.js)

<details>
<summary><strong>Why does the sample fund score 73 out of 100?</strong></summary>

The fund accepts $2–8 million and the investor writes checks of $2–14 million. The overlap covers the fund’s entire range but only half the investor’s. I used the investor’s range as the denominator, so the fund earns 12.5 of the 25 check-size points.

Strategy and geography add 45 points. One of two sectors matches, adding another 15. The model rounds 72.5 to 73. [Adjust the inputs](https://willemberry.github.io/willemberry-ui.github.io/#work) to see how the score changes.

</details>

## [Prestige, Pedigree, and Capital](https://willemberry.github.io/willemberry-ui.github.io/#history)

*UC Berkeley · History thesis*

How did an investment bank come to be known by the shoes its partners wore? My thesis examines how social background shaped the reputation of American investment banks between 1912 and 1953.
