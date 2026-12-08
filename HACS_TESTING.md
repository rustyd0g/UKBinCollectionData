# Midlothian HACS testing branch

This branch tests the Midlothian govService API implementation through the
existing Home Assistant integration. The upstream PR branch is
`MidlothianCouncil-GranicusAPI-PR`; these HACS-only changes should not be merged
into that PR.

- Testing branch: `MidlothianCouncil-GranicusAPI-HA`
- Fork: <https://github.com/rustyd0g/UKBinCollectionData>
- Upstream base: `0.173.9` (`d48bdba060fb4d9eae8572bf717932a67adffd94`)
- Integration version: `0.173.9-dev.20261208`
- Scraper package version: `0.173.5.dev20261208`
- Pinned package/configuration source: `547c1ccc241de964ba326472ea792bce21a67d92`

The integration manifest installs the scraper from a commit-pinned GitHub ZIP,
not the normal PyPI release. This needs no Git executable in Home Assistant.
The council configuration URL uses the same commit, so Midlothian setup asks
for a UPRN and does not require Selenium.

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
5. Download the fork. The initial download may use its normal master/release;
   select the testing branch in the next step before restarting.
6. Find the HACS update entity for the **rustyd0g fork**. In Home Assistant's
   **Developer tools > Actions**, call the following action, replacing the
   example entity ID with that actual update entity:

   ```yaml
   action: update.install
   target:
     entity_id: update.replace_with_fork_update_entity
   data:
     version: MidlothianCouncil-GranicusAPI-HA
   ```

   HACS supports public branches and full commit SHAs through this action.
   The entity must track the fork: using the official repository's entity
   cannot install a branch that exists only in the fork. A GitHub prerelease
   or a change to the default branch is not needed.
   If HACS already records this branch name as installed, use the latest full
   HA commit SHA instead, as described under **Refresh this test build**.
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

## HACS update prompts while testing

Installing this branch once does not make HACS track its future commits.
HACS can still offer the fork's normal master/release as an update. Accepting
that update replaces the test integration. To dismiss the currently offered
update without changing the installed code, use the fork's update entity:

```yaml
action: update.skip
target:
  entity_id: update.replace_with_fork_update_entity
```

Skipping hides only that offered version; a later master/release update can
produce another prompt. Leave automatic updates off while testing. If you
accidentally accept a normal update, reinstall this branch (or its latest
full HA commit SHA) using `update.install`, then restart Home Assistant.
Your existing UPRN-based configuration entry can stay in place.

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
4. Bump the integration's test version, update this document, and commit.
5. Push the branch. Obtain the full 40-character SHA of the final HA commit
   with `git rev-parse MidlothianCouncil-GranicusAPI-HA`, or copy it from that
   branch's latest commit on GitHub.
6. Install that final HA commit with the action below, then restart Home
   Assistant. HACS may reject repeating the branch name when its recorded
   installed version already equals that name; a new commit SHA identifies
   the refreshed build explicitly.

```yaml
action: update.install
target:
  entity_id: update.replace_with_fork_update_entity
data:
  version: "REPLACE_WITH_FULL_40_CHARACTER_HA_COMMIT_SHA"
```

Use the final HA commit, not the earlier package/configuration source pin
listed at the top of this document. The final commit includes the new pins.

Do not create release tags merely to install this branch: the repository's
normal tag workflow publishes packages to PyPI and builds Docker images.

## References

- [HACS custom repositories](https://www.hacs.xyz/docs/faq/custom_repositories/)
- [HACS branch/commit installation](https://www.hacs.xyz/docs/use/entities/update/#install-action)
- [Home Assistant skip-update action](https://www.home-assistant.io/actions/update.skip/)
- [Home Assistant integration requirements](https://contributors.home-assistant.io/core/integrations/manifest/#requirements)
