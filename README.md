# scott-adams.ai

The front page of [scott-adams.ai](https://scott-adams.ai/). It introduces five open-source projects, lists two more repositories and links to recent posts and articles.

It is one HTML page and one stylesheet. There is no build step and no JavaScript, and nothing is loaded from any other site.

| File | What it is |
| --- | --- |
| `index.html` | The page |
| `styles.css` | Its colours, type and layout. The colours are the variables at the top |
| `assets/img/` | Pictures |
| `assets/fonts/` | Mona Sans, under the SIL Open Font License |
| `articles/`, `repos/` | Addresses from the earlier site. Each sends the visitor to the original on LinkedIn or GitHub |

## Add a post or an article

Open `index.html` and find `Posts and articles`. Copy one `<li>` to the top of the list, then change its link, picture, title, sentence, date and type:

```html
<li>
  <a href="https://www.linkedin.com/pulse/...">
    <img src="assets/img/post-name.webp" width="940" height="529" loading="lazy" alt="">
    <h3>Title</h3>
    <p>One sentence on what it says.</p>
    <small><time datetime="2027-01-15">15 January 2027</time> <span>Article</span></small>
  </a>
</li>
```

The first two entries are shown large, with their picture and sentence. The third and all after it become one line each, so older entries need no changes. The picture is optional. If there is one, make it 16 by 9 and about 940 pixels wide.

## Pictures for phones

Four of the panes have a second picture with `-phone` in its name. It is a closer crop, because a whole screen is too small to read on a phone. When you replace one of these pictures, replace both.

## The five projects

Four have a page of their own. The fifth, Group Functions Autopilot, goes straight to its repository, and https://scott-adams.ai/#agents opens the front page at that point.

| Page | Repository |
| --- | --- |
| [Cowork Scenario Library](https://scott-adams.ai/cowork-scenario-library/) | [scadam/cowork-scenario-library](https://github.com/scadam/cowork-scenario-library) |
| [Cowork Content Designer](https://scott-adams.ai/cowork-content-designer/) | [scadam/cowork-content-designer](https://github.com/scadam/cowork-content-designer) |
| [Reimagination Studio](https://scott-adams.ai/reimagination-studio/) | [scadam/reimagination-studio](https://github.com/scadam/reimagination-studio) |
| [Copilot Connector Studio](https://scott-adams.ai/connector-studio/) | [scadam/connector-studio](https://github.com/scadam/connector-studio) |
| [Group Functions Autopilot](https://scott-adams.ai/#agents) | [scadam/ess-mcp](https://github.com/scadam/ess-mcp) |

## Preview

```powershell
node .vscode/preview-server.cjs
```

Then open http://127.0.0.1:4173. The links to the four pages work only on the live site.

## Publish

GitHub Pages serves the `main` branch, so a change on `main` is live within a minute or two. The address is in `CNAME`. At the domain registrar, `scott-adams.ai` has four A records (185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153), and `www` is a CNAME for `scadam.github.io`.
