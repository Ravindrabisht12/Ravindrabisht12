<p>
<a href="https://ravindrabisht.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/hero-night-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-dawn-still.webp">
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-night.webp">
    <img src="assets/hero-dawn.webp" width="100%" alt="Ravindra Bisht, in large letters behind the Himalaya as seen from Almora">
  </picture>
</a>
</p>

I'm a software engineer from Almora, a hill town in the Indian Himalaya. I'm most curious about **machine learning and AI research**, especially for the languages most models leave out. Right now I'm teaching a translation model Kumaoni, my mother tongue.

I also like building tools I wish existed: for AI agents, web experiments, security and accessibility. In my free time I make small interactive things, just to see what's possible. I mostly write JavaScript, TypeScript, React and Node, with Python for the language models.

**[ravindrabisht.com](https://ravindrabisht.com/)** &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/ravindra10/) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/Ravindra10) &nbsp;·&nbsp; [YouTube](https://www.youtube.com/@PaperNotesStudio)

<br>

## Teaching a model my mother tongue

<a href="https://ravindrabisht.com/kumaoni/"><img src="assets/kumaoni.webp" width="100%" alt="The Kumaoni phrase “तुम का बे छा?”, read “tum kaa be chhaa?”, meaning “Where are you from?”, over the Himalaya at sunset"></a>

Meta's NLLB-200 translates between 200 languages. Kumaoni isn't one of them, so I fine-tuned it on 900 Hindi and Kumaoni sentence pairs. On 100 human-checked test sentences, its chrF++ score rose from **14.7 to 68.3**. It's an early version: good with short everyday lines, weaker on long ones.

[How it works](https://ravindrabisht.com/kumaoni/) &nbsp;·&nbsp; [Get the model](https://huggingface.co/Ravindra10/nllb-hindi-kumaoni) &nbsp;·&nbsp; [Mera Uttarakhand](https://merauttarakhand.com/), a free archive where native speakers can record their voices

<br>

## Tools I wished somebody had already made

### [Blobby](https://github.com/Ravindrabisht12/blobby): a design canvas your AI drives

<a href="https://useblobby.com/"><img src="assets/blobby.webp" width="100%" alt="The Blobby editor in its dark theme, with Claude Code designing a plant shop page"></a>

Ask Claude, Cursor or Codex for a page and it builds real HTML and CSS on the canvas. Click an element, leave a comment, and your AI makes the fix. Blobby has no model of its own, so it needs no API key.

[useblobby.com](https://useblobby.com/) &nbsp;·&nbsp; [Source](https://github.com/Ravindrabisht12/blobby) &nbsp;·&nbsp; [Product Hunt](https://www.producthunt.com/products/blobby-2)

### [iamsecure](https://github.com/Ravindrabisht12/iamsecure): a scanner that asks whether the bug can reach you

```bash
npx iamsecure
```

It traces your imports, then ranks each finding by its risk in your app instead of its raw score. Zero dependencies. Here are its 113 findings in OWASP Juice Shop, ranked both ways:

| | Critical | High | Medium | Low |
| :-- | --: | --: | --: | --: |
| Raw severity | 16 | 51 | 44 | 2 |
| **Real risk** | **16** | **40** | **44** | **13** |

### More tools

- **[AB Test Detector](https://github.com/Ravindrabisht12/ab-test-detector)** shows which experiments a page is running and which variant you're in. Works with Optimizely, VWO, Convert, AB Tasty and Adobe Target. [Add to Chrome](https://chromewebstore.google.com/detail/ab-test-detector/nhcncmmhinbmgdnjcffmgedmhhbmkhfg)
- **A11y Scanner** finds WCAG and ARIA issues from a DevTools panel and tells you what to fix. [Add to Chrome](https://chromewebstore.google.com/detail/a11y-scanner/biebdbcmdpkmndakbacphffnfepajedl)
- **[axe-devtool-mcp](https://github.com/Ravindrabisht12/axe-devtool-mcp)** runs accessibility audits from inside Claude Code or Cursor.
- **[Bridge](https://github.com/Ravindrabisht12/bridge)** sits between AI apps and their MCP servers, logs every tool call and runs your rules on it. Early development.
- **[bee](https://github.com/Ravindrabisht12/bee)** is a package manager for AI-agent skills. Pin them once and every teammate's agent works the same way.
- **[trello-mcp](https://github.com/Ravindrabisht12/trello-mcp)** and **[whatsapp-mcp](https://github.com/Ravindrabisht12/whatsapp-mcp)** let an AI assistant use Trello and WhatsApp.

<br>

## To read and to play with

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://software-dev-book.vercel.app/"><img src="assets/papernotes.webp" width="100%" alt="PaperNotes home page, with the headline “System design you can see working”"></a>
      <p><b><a href="https://software-dev-book.vercel.app/">PaperNotes</a></b><br>Two free interactive books on system design. Add a server, kill a cache, race two writes, and see what breaks.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://bawadi.ravindrabisht.com/"><img src="assets/bawadi.webp" width="100%" alt="A 3D Indian stepwell at night, its stairs lit by rows of oil lamps"></a>
      <p><b><a href="https://bawadi.ravindrabisht.com/">Bawadi</a></b><br>An Indian stepwell, cut into a web page. Turn it, watch the water rise through the year, light its lamps after dark.</p>
    </td>
  </tr>
</table>

I also write [daily-concept-drill](https://github.com/Ravindrabisht12/daily-concept-drill), JavaScript drills for mentoring junior developers.

<br>

## Working on a language like mine?

I'd like to hear about it. I'm also happy to talk about machine learning, AI research, or a test that won't fire. [Message me on LinkedIn](https://www.linkedin.com/in/ravindra10/).

<sub>The mountains are real elevation data, stretched 1.5 times taller and drawn by the code behind <a href="https://ravindrabisht.com/">my site</a>. Heights: <a href="https://registry.opendata.aws/terrain-tiles/">Terrain Tiles</a>, including SRTM data courtesy of the U.S. Geological Survey. Town lights: <a href="https://www.openstreetmap.org/copyright">© OpenStreetMap contributors</a>.</sub>
