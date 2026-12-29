![Code 2 Video Lab](docs/images/readme-cover.png)

# Code-2-Video-Lab

[中文](README.md) · **English** · [**Visit the showcase**](https://mavcui.github.io/Code-2-Video-Lab/)

**How far can code go in making pictures move? 177 entries, each one traceable to its source.**

Someone made an 83-second three.js film in three hours. Someone else wrote a 49-minute movie entirely in code. Work like this is scattered across GitHub and X, and after enough reposts all that survives is one astonishing number. This showcase brings it together, so you can see the picture, find the maker, and tell what nobody has explained.

![177 entries by industry and type: art and experiment 54, brand and marketing 28, games and interaction 22, education 19, data and tools 19, media and publishing 15, space and architecture 11, life and consumer 7, research and models 2](docs/images/figure-wall.svg)

## One brief, two bills

One creator asked two models for the same 25-second rocket launch. [The case study](https://mavcui.github.io/Code-2-Video-Lab/studies/rocket-launch-cost/) records the numbers they published:

| | Fable 5.2 | Opus 5.5 |
|---|---:|---:|
| Bill | $23.45 | $10.35 |
| Time | 32 minutes | 24 minutes |
| Retries included? | Not stated | Not stated |

The last row matters as much as the first two. Without it, $10.35 looks like a price. With it, you know it is the record of a single run. All 24 case studies say where their numbers came from and what is missing.

<sub>Figures from the [creator's post](https://x.com/Bhavani_00007/status/2119902204320780676); not reproduced by this project.</sub>

## Look around

[![The showcase home page, with filters for industry, type and tech stack](docs/images/home.jpg)](https://mavcui.github.io/Code-2-Video-Lab/)

- **Choosing a tool?** Start with 12 open-source projects, including Remotion, HyperFrames, OpenFilm and fframes. Then look at finished work made with similar tools.
- **Estimating a cost?** Filter by 精读 (case studies) for the spend, time and token counts their makers disclosed.
- **Looking for ideas?** Open any of 100 web cases and press 在站内运行 (run here) to scroll, click and play.
- **Want proof from industry?** See 10 company cases, including HeyGen, Digital Samba and GitHub Unwrapped.

![A creator's original page running inside its case entry](docs/images/case-embed.jpg)

## How entries are written

- **If we didn't run it, we say so.** Every image comes from the creator or official material.
- **Every claim has a speaker.** Creator statements, machine logs and third-party tests are labeled separately, and our own views are signed.
- **Gaps stay gaps.** Missing evidence is marked 未说明, "not stated", never guessed.
- **No rankings.** Tasks and pricing differ, so numbers aren't compared across cases.
- **A code license is not a media license.** The two are recorded separately.

A script enforces part of this. The site won't build if a source record is missing, a preview file doesn't exist, or a project entry claims we tested it.

## Run it locally

```bash
npm install
npm run dev        # http://localhost:4321
```

<details>
<summary><strong>Build and checks</strong></summary>

```bash
npm run check      # validate, including external links
npm run build      # validate and build into dist/
npm run preview    # preview the build
```

Offline, use `SKIP_LINK_PROBE=1 npm run build` to skip the external links.

| Check | If it fails |
|---|---|
| Required fields, unique slugs, industry and tech vocabulary | Build stops |
| Cover, thumbnail and motion preview files | Build stops |
| A source record for every piece of media | Build stops |
| Analysis length, related entries, "we tested it" wording | Build stops |
| Third-party links respond | Logged in `reports/外链人工复核.md`; build continues |

The site uses Astro 5 and plain CSS. The output is fully static, with no frontend framework.

</details>

<details>
<summary><strong>Add an entry</strong></summary>

1. Confirm there is a real, matching image, and that you can state the basis for using it.
2. Create a `.md` file in the right folder under `src/content/`, using the fields in `src/content.config.ts`.
3. Write it up: four questions for a project, technical notes for a web case, production details and limits for a work, process and cost basis for a study.
4. When `npm run check` passes, change `status` from `draft` to `published`.

</details>

<details>
<summary><strong>Repository layout</strong></summary>

```text
src/
  content/
    projects/    12 projects, plus 1 draft
    cases/       100 web cases
    works/       31 AI-made works
    studies/     24 case studies
    practice/    10 company cases
  pages/         showcase, five detail templates, about
  components/    shared card
  data/          industry, tech and type vocabularies
  styles/        site styles
public/media/    243 preview files, 59 of them video
public/decision-report/  standalone tool selection report
scripts/         validation and build
docs/            selection notes, checklists, media registry
data/            internal verification records, not used by the site
```

</details>

<details>
<summary><strong>Deploy</strong></summary>

**GitHub Pages**, where the live site runs:

```bash
npm run deploy:gh
```

This builds the site, adds the `/Code-2-Video-Lab` prefix to internal paths, and pushes to the `gh-pages` branch.

**Vercel**:

```bash
npx vercel --prod
```

`vercel.json` is already set up. Don't set `BASE_PATH` when deploying to a root domain.

</details>

## Good to know

- **The site is in Chinese.** English covers this README and the [introduction](docs/INTRO.en.md).
- **Updates are manual.** The last pass was on 2026-11-16.
- **Media permissions aren't individually confirmed.** All 243 previews are credited, linked and used to introduce the work. Contact the rights holders before any commercial reuse.
- **One original post is gone.** The source for case study 12 returns a 404, and its page says so.

## License

The site code is [MIT](LICENSE). Written analysis belongs to this project and preview media to its creators; **neither is covered by the MIT license**. Thank you to everyone who shared their work and how they made it.

More: [Introduction](docs/INTRO.en.md) · [Selection and categories](docs/首批项目选择说明.md) · [Case study notes](docs/精读说明.md) · [Media and license registry](docs/媒体与许可登记.md) · [Release checklist](docs/发布检查表.md) · [Page checklist](docs/页面验收清单.md)
