# Third-party licenses for project skills

This index covers the skills recorded in [the lockfile](../../skills-lock.json),
which lists the direct upstream revisions. The [frozen restore](../../README.md#restore-project-skills)
puts copies in `.agents/skills/`; links into that directory work after restoration.
Git no longer tracks the restored files. If redistributing skill copies, include
the applicable [license files](licenses/) and attribution. The license files
preserve the upstream text and notices verbatim.

## Matt Pocock skills and HumanLayer material in `pr`

- **Matt Pocock — MIT.** The 15 `mattpocock/skills` entries in the lockfile come
  from [`558baad362af1352fb24c7998d758ba15ed8d581`](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581).
  Keep the complete [MIT license and Matt Pocock copyright notice](licenses/matt-pocock-skills-MIT.txt).
- **Dex Horthy / HumanLayer — MIT.** [`pr/CREDITS.md`](../../.agents/skills/pr/CREDITS.md)
  credits `show-me`. The `pr` skill metadata identifies the more specific
  source: [`humanlayer/skills`, `plugins/show-me/skills/show-me/SKILL.md`](https://github.com/humanlayer/skills/blob/bba9d13ab34f0a87f1cc33df4dd196372393ddfc/plugins/show-me/skills/show-me/SKILL.md).
  Horthy [introduced the skill](https://github.com/humanlayer/skills/commit/a2e3bf7616aee174df80306e88001978328807dc)
  and [added the matching placement guidance](https://github.com/humanlayer/skills/commit/6ab9013a10c28f5046f7f999549cd5328a0b30d7).
  The matching source is verifiable at `bba9d13ab34f0a87f1cc33df4dd196372393ddfc`;
  the adapter did not record the exact commit it copied. The relevant repository
  is `humanlayer/skills`, not the separate Apache-licensed `humanlayer/humanlayer`
  repository. No `NOTICE` file was present at the checked `humanlayer/skills`
  revisions. MIT requires retention of the copyright and permission notice,
  not a separate modification notice. Keep the complete [HumanLayer MIT license](licenses/humanlayer-skills-MIT.txt)
  and the existing credits. Matt Pocock adapted the visual examples and
  placement guidance from a conversation aid to the PR Summary, leaving out
  the standalone HTML-artifact instructions. This project did not adapt `pr`
  further.

## Eight previously installed skills

| Installed skills | Verified upstream revision | License and notices |
| --- | --- | --- |
| `context7-mcp` | [`upstash/context7` at `65ac339ddf799c02914a36870121e204a86fdd76`](https://github.com/upstash/context7/tree/65ac339ddf799c02914a36870121e204a86fdd76/skills/context7-mcp) | MIT. Keep the complete [Upstash MIT license and copyright notice](licenses/upstash-context7-MIT.txt). |
| `neon`, `neon-postgres` | [`neondatabase/agent-skills` at `7fe7e4b6a1f8782c4c7f479f26c61bba45707fbb`](https://github.com/neondatabase/agent-skills/tree/7fe7e4b6a1f8782c4c7f479f26c61bba45707fbb) | [Apache-2.0](licenses/Apache-2.0.txt). No upstream `NOTICE` file was present. Keep the license and retain applicable upstream attribution notices. Mark any future modified files as changed. |
| `modern-web-guidance` | [`GoogleChrome/modern-web-guidance` v1.0.5 at `f86bda736bdb4cf7391e097b74adb0c2c8b700d0`](https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance) | Upstream declares [Apache-2.0](licenses/Apache-2.0.txt) for software code and [CC BY 4.0](licenses/CC-BY-4.0.txt) for documentation under `guides/`. See the attribution below. There was no upstream `NOTICE` file. The Apache texts at the Google and Neon pins are identical. |
| `deploy-to-vercel`, `vercel-composition-patterns`, `vercel-react-best-practices`, `web-design-guidelines` | [`vercel-labs/agent-skills` at `18e8440f8e9eebe072fe1617bf19af957e942a97`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills) | The pinned README declares MIT for the repository, and two skills also declare MIT in their frontmatter. No standalone `LICENSE`, `NOTICE`, or copyright notice for these skill copies was found at the pin. The separately sourced `web-design-guidelines` reference is covered below. |

All installed files for these eight skills match their pinned upstream files
byte-for-byte. The two Vercel pattern skills omit upstream `metadata.json`
files; no installed file content was changed. The applicable full license
texts were absent from this repository before this inventory.

### Modern Web Guidance attribution

Credit **Modern Web Guidance** and its contributors, link to the
[pinned distribution](https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance),
and retain its existing source credits. This project redistributes the files
unchanged. For the guide text, see the [complete CC BY 4.0 legal code](licenses/CC-BY-4.0.txt)
and [license URL](https://creativecommons.org/licenses/by/4.0/). The authors'
[source release](https://github.com/GoogleChrome/modern-web-guidance-src/tree/2dec81681c6730166f45a76ed27c0b202c148cf1/guides/modern-web-guidance)
also places the original skill instructions under `guides/`.

The [pinned upstream README](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md#license) states:

> Portions of the documentation in this project are derived from [MDN Web Docs](https://developer.mozilla.org/) by Mozilla Contributors and [W3C](https://www.w3.org/), [WHATWG](https://whatwg.org), and [IETF](https://www.ietf.org) specifications.

The `figure` definition in `guides/html/html.md` is an abridged quote of the
[WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/grouping-content.html#the-figure-element).
The [verified historical source](https://github.com/whatwg/html/blob/a1089b6eb25800f9ec2fd5f091bbbc7edfc1e9e8/source)
includes a parenthetical that the guide omits. Keep the [complete WHATWG
license and copyright notice](licenses/whatwg-html-LICENSE.txt), which includes
CC BY 4.0 and the BSD-3-Clause terms for portions incorporated into source code.
This project did not alter the abridged quote.

### Vercel Web Interface Guidelines reference

`web-design-guidelines/references/command.md` is byte-identical to
[`vercel-labs/web-interface-guidelines/command.md` at `434b7f91364665f2f733b310ec54809bf8f37937`](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md),
the source identified in the skill. Keep its [complete Vercel Labs MIT license
and copyright notice](licenses/vercel-web-interface-guidelines-MIT.txt). This
notice is for that reference; it does not establish the copyright notice for
the separate `vercel-labs/agent-skills` repository.

## Remaining publication blockers

- **Vercel skill copies:** Obtain or confirm the applicable copyright and
  permission notice for the four filesets published by `vercel-labs/agent-skills`.
  The upstream MIT declaration is verified; a copyright line for the separate
  guidelines repository must not be substituted for a missing notice.
- **Modern Web Guidance source credits:** The upstream README credits MDN,
  W3C, WHATWG, and IETF in aggregate. Beyond the identifiable `figure` quote,
  the consulted release and its source did not supply a passage-to-source map
  for the installed guides. Confirm any additional copied or adapted material
  and its applicable source notices with upstream before publication. Do not
  assume the aggregate credit settles all underlying license obligations.
