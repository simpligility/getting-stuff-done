---
name: trinodb-website
description: Work on the Trino project website in the trinodb/trino.io repository. Covers the Jekyll and Netlify setup, the local build, blog post conventions and front matter, the data files behind the ecosystem, users, and sponsors pages, the Trino Community Broadcast episode collection, the custom Liquid tags, and the linking traps. Child skill of the trinodb family. Load it before adding or editing any content on trino.io.
---

# Trino website

Use this skill when working in a clone of
[trinodb/trino.io](https://github.com/trinodb/trino.io), the source of the
[Trino website](https://trino.io).

It builds on the shared context in the `trinodb` skill. Load that skill first.

Writing style for all site content follows the
[Google developer documentation style guide](https://developers.google.com/style),
as described in the `trinodb` skill. When writing for Manfred, the
conventions in `manfred-writing` apply on top of it.

## The stack

The site is built with [Jekyll](https://jekyllrb.com) and hosted on
[Netlify](https://www.netlify.com). Content is Markdown and HTML with Liquid
templating. Netlify builds with `bundle exec jekyll build` and publishes
`_site`, using the Ruby version declared in `netlify.toml`. Plugins in use are
`jekyll-sitemap`, `jekyll-seo-tag`, `jekyll-compose`, and `jekyll-paginate`.

## Repository layout

| Path | Contents |
|---|---|
| `_posts` | Blog posts, one Markdown file per post |
| `_episodes` | Trino Community Broadcast episodes, one file per episode |
| `_data` | `tools.yml`, `users.yml`, and `sponsors.yml` drive the generated pages |
| `_layouts` | `default`, `page`, `blog`, `post`, and `episode` |
| `_includes` | Header, footer, hero, table of contents, and the tool and user list renderers |
| `_plugins` | Custom Liquid tags in `youtube.rb` and `download.rb` |
| `assets/blog` | Blog post images, either a single file or a per-post directory |
| `assets/images/logos` | Tool, user, and sponsor logos |
| `ecosystem` | The ecosystem pages that render `tools.yml` |
| `development` | Contribution process, roles, and vision pages |
| `blog`, `broadcast` | Index, archive, and feed pages for the two collections |
| `_config.yml` | Site configuration and custom variables |
| `netlify.toml` | Build settings and every redirect |

## Build and preview locally

The [README in the repository](https://github.com/trinodb/trino.io/blob/master/README.md)
documents the full local setup and the commands to run the site, and it is kept
current. Follow it rather than any version recorded in this skill, because the
required Ruby, bundler, and Netlify CLI versions change over time. Read the
README in the clone at hand before the first build.

Three things the README does not spell out:

* **A bundler mismatch looks like a broken Ruby.** The README says to install
  the bundler version recorded at the end of `Gemfile.lock`. Skipping that step
  fails with a `cannot load such file` error naming a missing bundler
  executable, which reads like a broken Ruby install but is only a missing gem
  version. Install the recorded version and run `bundle install` again. The
  same error also appears when `gem list` shows the recorded version but its
  gem directory is gone, an orphaned gemspec. Until
  `gem install bundler -v <recorded-version>` repairs the install,
  `bundle _<installed-version>_ exec jekyll build --future` with another
  installed Bundler 4 version works around it. More than one version can be
  orphaned at the same time, so probe with
  `bundle _<installed-version>_ --version` and use one that answers.
* **Plain Jekyll ignores redirects.** The helper script does not apply the
  redirects in `netlify.toml`. Verify anything that depends on a redirect
  through `netlify dev` instead.
* **A build is faster than a server.** Running
  `bundle exec jekyll build --future` is the quickest way to confirm that new
  content compiles and that Liquid tags such as `post_url` resolve. It writes
  to `_site`, which is ignored by git.

## Blog posts

Create a file in `_posts` named `YYYY-MM-DD-slug.md`. The date in the file name
sets the publication date and the permalink, which `_config.yml` defines as
`/blog/:year/:month/:day/:title.html`.

Front matter:

```yaml
---
layout: post
title: "Trino JavaScript packages are back on npm"
author: "Manfred Moser"
excerpt_separator: <!--more-->
image: /assets/blog/some-image.png
---
```

* `title` uses sentence case.
* `author` is a plain string of names only, with several authors separated by
  commas, such as `"Manfred Moser, Mateusz Gajewski"`. Never add a company or
  any other affiliation to an author name. The Trino blog credits people, not
  their employers. Around eighteen posts carry a company name against this
  convention, almost all of them from 2019 to 2021, and they are candidates for
  cleanup rather than a precedent to follow.
* `excerpt_separator` with a `<!--more-->` marker in the body controls what the
  blog index shows as the preview. Put the marker after the opening one or two
  paragraphs.
* `image` is optional. When present, the post layout renders it at the top of
  the post, above the body, so there is no need to repeat it in the content.

Images go in `assets/blog`, either as a single file named after the post or in a
per-post directory for a post with several images. Reuse an existing logo from
`assets/images/logos` when a post continues an earlier topic, which keeps the
visual connection between related posts.

Commit messages for post additions follow the pattern used in the repository,
such as `Add blog post about Java 24 upgrade`.

## Linking conventions

Internal links are relative to `site.baseurl` and point at the built `.html`
path:

```markdown
[Trino Slack]({{ site.baseurl }}/slack.html)
[Trino Web UI]({{ site.baseurl }}/docs/current/admin/web-interface.html)
```

Link to another post with `post_url` and the file name without the extension,
which fails the build if the target does not exist:

```markdown
[the earlier post]({{ site.baseurl }}{% post_url 2024-11-18-javascript %})
```

Older posts use `{{site.baseurl}}` without spaces. Both forms work.

Two traps:

* **Ecosystem anchors.** `/ecosystem/client` and `/ecosystem/client.html` are
  redirects to the ecosystem index, and a redirect drops the fragment. A link
  such as `/ecosystem/client#vscode` therefore lands on the index rather than on
  the entry. Link to the real page instead, such as
  `/ecosystem/client-application.html#vscode` or
  `/ecosystem/client-driver.html#javascript`. The fragment is the `anchor` value
  from `_data/tools.yml`, which is not always the obvious name. Some old posts
  still carry the broken form.
* **Documentation links.** `/docs/*` proxies to the hosted documentation, so a
  documentation page that was renamed or removed in a later Trino release breaks
  a `docs/current` link silently. Confirm the URL before using it.

## Data-driven pages

Three data files generate large parts of the site. Editing an entry is the
normal way to update the ecosystem, users, and sponsors pages, and there is no
page to edit alongside it.

`_data/tools.yml` drives the [ecosystem pages]({{ site.baseurl }}/ecosystem/).
Every entry has `name`, `anchor`, `category`, `owner`, `logo`, `logosmall`,
`description`, and `links`:

```yaml
- name: Alluxio
  anchor: alluxio
  category: data-lake
  owner: trinodb
  logo: /assets/images/logos/alluxio.png
  logosmall: /assets/images/logos/alluxio-small.png
  description: |
    Multi-paragraph Markdown description.
  links:
    - urltext: Alluxio
      url: https://www.alluxio.io/
```

The `category` value must be one of `client-driver`, `client-application`,
`data-lake`, `data-source`, or `add-on`, which selects the page the entry
appears on. A Model Context Protocol server for Trino is a
`client-application`. The `owner` value is `trinodb` for anything the Trino
community maintains and `other` for everything else, which splits each page
into an official and a third-party section. The `anchor` value is the URL
fragment, so keep it stable once published.

`_data/users.yml` drives the home page and the users page, and adds `highlight`
and `testimonial` fields. `_data/sponsors.yml` drives the sponsor display and
adds `highlight`, `position`, and `logobalanced`.

Logos live in `assets/images/logos` as a matched pair, a full size image at
500 by 400 pixels and a `-small` variant at 250 by 200 pixels, both PNG. The
point of the size rule is to keep files small. A logo made from a Retina screen
capture declares 144 dpi in its `pHYs` chunk and comes in at double the pixels,
so a 144 dpi value is the tell for a capture that needs resizing. A missing
chunk is fine, since browsers ignore DPI entirely. Check the pixel dimensions
with `file` and compare the file size with the folder. The median is around
22 KB for a 500 by 400 logo and 13 KB for the small variant, and nine out of
ten full size logos stay under 60 KB. Accept anything up to that size, and ask
for an optimized file beyond it. Note that `sips` reports 72 dpi when the chunk
is absent, so it cannot distinguish a declared 72 dpi from no declaration.

Entries in `tools.yml` are in alphabetical order by `name`, ignoring case, so
a new entry goes in at its sorted position. The sort key is the visible `name`
and never the `anchor`, since several anchors differ from the name, such as
`sql-server` for Microsoft SQL Server and `opa` for Open Policy Agent. The
comparison is character by character, so a space sorts before a letter or a
hyphen: Open Policy Agent comes before OpenAPI, and Trino Gateway before
Trino-lb.

### Reviewing a tool or user entry

Most new `tools.yml` and `users.yml` entries come from the tool's own author
or the company's own staff. Check these before accepting one:

* **No CLA is needed.** The CLA bot comments on every pull request, but Martin
  Traverso has confirmed that pull requests which only add a tool or a user
  entry can merge without a signed CLA. Do not hold one up for it.
* **Trino-specific content is required.** A tool entry needs at least one link
  to content about using the tool with Trino, such as a blog post, a demo
  video, a documentation page, or a plugin page with connection instructions.
  A product homepage and a generic source repository do not count. A user
  entry needs the same evidence of actual Trino use, either as a link to a
  public engineering post or, failing that, as concrete detail in the
  testimonial about what the company queries with Trino. Ask the contributor
  to add it rather than merging without it.
* **The description says what works, not what does not.** Drop sentences
  listing unsupported features. A scope statement such as "read-only" is fine.
* **The description is factual, not marketing.** Write "open source" without a
  hyphen, which is the dominant form in the file. Replace a count such as
  "130+" with "more than 130", or drop the claim when it says nothing about
  Trino.
* **The entry is at its alphabetical position** in the file.
* **The logo pair is correct**, as described in
  [Data-driven pages](#data-driven-pages), with the logo filling the canvas
  rather than floating in whitespace.
* **One commit** with a subject in the repository style, such as
  `Add Tabularis to ecosystem client applications` or
  `Add Wordfully to Trino users list`. Squash a multi-commit contribution when
  maintainer edits are enabled, keeping the contributor as author.

To inspect the files of a pull request without credentials, which also works
where `gh` cannot reach GitHub, fetch its head over HTTPS into the clone. The
logos are then available with `git show FETCH_HEAD:<path>`:

```
git fetch https://github.com/trinodb/trino.io.git pull/<number>/head
git diff master...FETCH_HEAD -- _data
```

## Trino Community Broadcast episodes

Episodes are a Jekyll collection in `_episodes`, one file per episode, named
after the episode number, such as `69.md`. The `episode` layout reads `title`,
`date`, `image`, `introduction`, `lang`, `youtube_id`, `wistia_id`, and
`sections`. The `sections` list is a sequence of `time` and `title` pairs that
renders the chapter list.

For the full episode workflow, from the announcement on the broadcast page to
the episode page pull request, use the `trinodb-community-broadcast` skill.

## Custom Liquid tags

Three tags are defined in `_plugins` and available in any page:

* `{% youtube VIDEO_ID %}` embeds a responsive YouTube player.
* `{% downloadGH trino-server .tar.gz %}` renders a download button for a GitHub
  release asset of the current Trino version.
* `{% downloadMC trino-jdbc .jar %}` renders the same for a Maven Central
  artifact. Note the constraint recorded in the `trinodb` skill, that
  server tarballs and plugin archives are no longer published to Maven Central
  as of Trino 477, so new download buttons for those belong on `downloadGH`.

Both download tags read `site.trino_version`, so they never need a hardcoded
version.

## Trino release bumps

A new Trino release needs a single change, the `trino_version` value in
`_config.yml`. Every download button and version reference derives from it. The
commit convention is `Update to Trino 483`.

## Redirects

Every redirect lives in `netlify.toml` rather than in front matter. Add one when
a page moves or when an old URL is still linked from elsewhere. Remember that a
redirect discards the fragment, so a redirect is not a substitute for an
anchored link.

The `/blog/assets/*` redirect maps to `/assets/blog/:splat`, which is why some
older posts reference images under a `/blog/assets` path.

## Contributing

The website follows the same process as the rest of the project, described on
the [development process page](https://trino.io/development/process.html) and in
the `trinodb` skill. Fork the repository, keep `upstream` pointing at
`trinodb/trino.io`, work on a branch, and open a pull request.

**Fork pull requests get no automatic deploy preview.** Since a Netlify policy
change on November 16, 2026, a deploy preview for a pull request from a fork
waits for manual approval by a member of the Netlify team, shown as a
"Deploy request pending review" comment from the Netlify bot. Manfred does not
have that access. A pull request from a branch in `trinodb/trino.io` itself
still builds a preview automatically. When a change needs the preview, such as
a Ruby version or dependency update, or anything that depends on redirects,
and the author has push access, push the branch to `upstream` and open the pull
request from there. If a fork pull request already exists, open a replacement
from the upstream branch, close the original with a comment that explains the
move, and note on the new pull request that approvals on the original carry
over. Pull requests from outside contributors stay on their forks and do
without a preview unless a Netlify team member approves it.

Commit messages follow the Chris Beams conventions. The process page explicitly
prohibits AI attribution footers such as `Co-authored-by:` or `Assisted-by:` on
Trino commits, and that applies to this repository too, including when preparing
work for Manfred. As the base `trinodb` skill spells out, the prohibition covers
every surface, not only commits: pull request descriptions, pull request and
review comments, and issues and issue comments must carry no AI attribution
either.

Before opening a pull request:

1. Build with `bundle exec jekyll build --future` and confirm there are no
   errors.
2. Preview the changed pages in a running server.
3. Check every new link, especially documentation and ecosystem links.
4. Confirm that new Markdown is hard wrapped at 80 characters, apart from long
   URLs that cannot be broken.
