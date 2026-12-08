# Midlothian HACS testing branch

This branch tests the Midlothian govService API implementation through the
existing Home Assistant integration. The upstream PR branch is
`MidlothianCouncil-GranicusAPI-PR`; these HACS-only changes should not be merged
into that PR.

- Testing branch: `MidlothianCouncil-GranicusAPI-HA`
- Fork: <https://github.com/rustyd0g/UKBinCollectionData>
- Upstream base: `0.173.9` (`d48bdba060fb4d9eae8572bf717932a67adffd94`)
- Integration version / fork release tag: `0.173.9.1`
- Scraper package version: `0.173.5.dev20261208`
- Pinned package/configuration source: `547c1ccc241de964ba326472ea792bce21a67d92`

The integration manifest installs the scraper from a commit-pinned GitHub ZIP,
not the normal PyPI release. This needs no Git executable in Home Assistant.
The council configuration URL uses the same commit, so Midlothian setup asks
for a UPRN and does not require Selenium.

The fourth integration version number identifies a custom build of the upstream
release. Publish it as a normal GitHub Release on this fork and install that
tag once: HACS then uses the release as its latest version instead of master.
The scraper package has its own lower version for rollback, explained below.

The integration domain remains `uk_bin_collection`. This replaces the code of
an existing UK Bin Collection installation; it is not a second integration
that can run alongside the official one. Other configured councils also use
this pinned library version while testing.

## Install using HACS

1. Take a Home Assistant backup before changing the installed integration.
2. If your current Midlothian entry uses only postcode and house number,
   disable that entry in **Settings > Devices & services** and keep it for
   rollback. The existing reconfiguration form cannot add a missing UPRN
   field; create a separately named test entry after installing this build.
3. If the official `robbrad/UKBinCollectionData` repository is installed in
   HACS, remove that installation from HACS before installing the fork. This
   removes integration files: install the fork before restarting Home
   Assistant. Keep your existing UK Bin Collection configuration entries in
   **Settings > Devices & services**; do not delete them just to switch code.
4. In HACS, open **Custom repositories** and add
   `https://github.com/rustyd0g/UKBinCollectionData` as an **Integration**.
   Use the repository URL, not a `/tree/` branch URL.
5. Once the fork release is published, download version `0.173.9.1` from HACS.
   If the initial download uses master or you already installed by commit,
   select the release explicitly in the next step before restarting.
6. Find the HACS update entity for the **rustyd0g fork**. In Home Assistant's
   **Developer tools > Actions**, call the following action, replacing the
   example entity ID with that actual update entity:

   ```yaml
   action: update.install
   target:
     entity_id: update.replace_with_fork_update_entity
   data:
     version: "0.173.9.1"
   ```

   HACS supports release tags, public branches and full commit SHAs through
   this action. The release must exist on GitHub; a Git tag alone does not
   make HACS discover it as the latest version.
   The entity must track the fork: using the official repository's entity
   cannot install a release that exists only in the fork. Publish this as a
   normal release, with GitHub's prerelease option unchecked, so HACS can find
   it without enabling beta updates. The fork's default branch can stay master.
7. Restart Home Assistant and allow its dependency installation to finish.
8. If you already have a working UPRN-based Midlothian entry, it can keep
   using that UPRN. Otherwise add a new **UK Bin Collection Data (Midlothian
   Test)** entry, use a distinct name such as **Midlothian API Test**, select
   **Midlothian**, and supply your property's UPRN. No Selenium server is
   needed for Midlothian.

If the setup still asks for postcode/house number and a Selenium server, check
that the test branch was downloaded, restart completed, and the pinned
configuration URL is reachable. Check this in a new entry: reconfiguring an
old entry continues to show only its previously stored address fields.
Check Home Assistant logs for dependency
installation failures if the integration does not load.

Only let one HACS repository manage `custom_components/uk_bin_collection`.
Avoid installing an official update over the test build while testing.

## HACS update prompts

After installing by the published tag, HACS should show `0.173.9.1` as both
installed and latest. Moving master does not change that release. Publish a
new custom release when another test build is ready; do not publish unrelated
upstream releases on this fork, since HACS would offer those too.

Publishing a release does not relabel an existing installation made by branch
name or commit SHA. Install the tag once to make the versions match. If HACS
still shows a master commit as latest, use **Redownload**, select the release,
and check that HACS is tracking the fork and the release is published, not a
draft or prerelease.

For unreleased development commits, HACS can offer the published release (or
master when the fork has no releases). To dismiss that particular offer
without changing the installed code, use the fork's update entity:

```yaml
action: update.skip
target:
  entity_id: update.replace_with_fork_update_entity
```

Skipping hides only that offered version; a later release can produce another
prompt. Leave automatic updates off while testing. If you install the wrong
build, reinstall the desired tag or full HA commit SHA using `update.install`,
then restart Home Assistant. Your existing UPRN-based entry can stay in place.

## Return to the official integration

Disable the separately named UPRN test entry, remove the fork installation
from HACS, download the official `robbrad/UKBinCollectionData` integration,
then restart Home Assistant. Re-enable the original Midlothian entry you
kept. If you did not keep an original entry and the official
scraper still requires postcode/house number, add a new entry using those
fields; the reconfiguration form cannot add them to a UPRN-only entry.

Although this build includes upstream `0.173.9`, the fork package deliberately
keeps a development version below `0.173.5`. It does not satisfy either the
older official `uk-bin-collection>=0.173.5` requirement or the current
`uk-bin-collection>=0.173.9` requirement, so Home Assistant will replace it
with a stable PyPI package when you restore either official integration.

## Refresh this test build

The dependency and configuration URLs are immutable pins. Updating only the
scraper file on this branch will not change the code Home Assistant installs.
When merging upstream, retain this branch's UPRN/API scraper and configuration.
Upstream's Selenium-only Midlothian address-matching tests do not apply to it
and are omitted from this branch.
For another test build:

1. Bring the desired scraper changes onto this branch.
2. Give the test library a new development version and commit those changes.
3. Point the manifest requirement and `INPUT_JSON_URL` at that source commit.
4. Bump the integration version (for example `0.173.9.2`), update this document,
   and commit. Metadata-only releases can reuse an unchanged package pin.
5. Publish the final HA commit as a fork release using the steps below. Install
   that release tag from HACS, then restart Home Assistant.

For an unreleased development build, push the branch, obtain its full
40-character SHA with `git rev-parse MidlothianCouncil-GranicusAPI-HA`, and
use the following action. HACS may reject repeating an already-installed
branch name; a new commit SHA identifies the refreshed build explicitly.

```yaml
action: update.install
target:
  entity_id: update.replace_with_fork_update_entity
data:
  version: "REPLACE_WITH_FULL_40_CHARACTER_HA_COMMIT_SHA"
```

Use the final HA commit, not the earlier package/configuration source pin
listed at the top of this document. The final commit includes the new pins.

## Publish a fork release

The release tag must point to the final HA commit, whose manifest version must
match the tag. For this build, the tag is `0.173.9.1`. Once the local tag exists,
push only this branch and tag:

```bash
git push origin MidlothianCouncil-GranicusAPI-HA 0.173.9.1
```

Create a [GitHub Release](https://github.com/rustyd0g/UKBinCollectionData/releases/new)
from that existing tag. Use a title such as **Midlothian HACS 0.173.9.1**, leave
**Set as a pre-release** unchecked, and publish it as the latest release.
No uploaded ZIP asset is required; HACS uses the tagged repository contents.
A tag without a published GitHub Release is not enough for update discovery.

The existing PyPI and Docker release jobs are restricted to the upstream
`robbrad/UKBinCollectionData` repository on this branch. Keep that guard when
merging future updates. The fork's upstream release workflow can stay disabled;
publishing the fork release manually does not require enabling it.

## References

- [HACS custom repositories](https://www.hacs.xyz/docs/faq/custom_repositories/)
- [HACS release discovery](https://www.hacs.xyz/docs/publish/integration/#github-releases-optional)
- [HACS branch/commit installation](https://www.hacs.xyz/docs/use/entities/update/#install-action)
- [Home Assistant skip-update action](https://www.home-assistant.io/actions/update.skip/)
- [Home Assistant integration requirements](https://contributors.home-assistant.io/core/integrations/manifest/#requirements)
