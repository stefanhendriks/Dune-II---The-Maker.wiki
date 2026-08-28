Maintainer runbook for cutting an official D2TM release (`vX.Y.Z`). Three steps.

## 1. Tag the commit

```sh
git checkout master && git pull
git tag v0.8.5 <commit>
git push origin v0.8.5
```

The tag must exist before step 2.

## 2. Run the release build

**Actions -> Build and publish release** with:

- `tag`: `v0.8.5`
- `official`: **checked**
- `previous_tag`: the previous release tag, e.g. `v0.8.0`

One run does everything:

- generates the chaptered changelog for `v0.8.0..v0.8.5` and writes it to the Wiki page `v0.8.5`
- builds all four platforms
- publishes Release `v0.8.5`: title `Version 0.8.5`, marked latest, body linking to `wiki/v0.8.5`, with `d2tm-{windows,linux,macos-arm,macos-intel}-v0.8.5.zip` attached
- closes the `v0.8.5` milestone (only after all four builds pass)

## 3. Flesh out the release body

Edit the `v0.8.5` GitHub Release: keep the changelog link, add a short summary of the headline changes and any credits.

---

## Dev, QA and RC builds

Same **Build and publish release** workflow, `official` **unchecked** (the default). `previous_tag` is ignored.

- `tag` can be a tag, a branch name, or a full commit SHA
- the release is named `manual-<tag|branch>` or `manual-<short-sha>`, never marked latest
- no changelog, no milestone change
- the `Cleanup` job deletes it after 30 days

Release candidates go through this path: dispatch with `tag = v0.8.5-rc1`, `official` unchecked, giving a throwaway `manual-v0.8.5-rc1`.
