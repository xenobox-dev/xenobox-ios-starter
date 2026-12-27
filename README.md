# XenoBox iOS starter

A one-screen SwiftUI app with one unit test, for your first XenoBox build in GitHub Actions. No Mac needed.

1. Select **Use this template** and create the repository in your GitHub organization. No organization yet? [Create a free one](https://github.com/organizations/plan).
2. Clone it on your computer (Windows, Linux or macOS).
3. In that folder, paste this into Claude Code, Codex or Cursor:

   ```text
   Read https://docs.xenobox.dev/start.md and get this repository building on XenoBox.
   ```

The agent adds a workflow with `runs-on: xenobox-macos-latest` and opens a pull request. XenoBox is paid: Mac time is $0.03/min, billed by the second, and your organization needs a saved card.

The Xcode project is generated from `project.yml` on the Mac, so there is no `.xcodeproj` to keep in sync. Docs: https://docs.xenobox.dev

## macOS job queued, stuck or cancelled?

If the job page in GitHub Actions says "The job was not acquired by Runner of type hosted", the job never got a Mac and none of its steps ran. You can try these on any runner:

- Run only the failed jobs again: `gh run rerun RUN_ID --failed`
- Move the steps that do not need a Mac, such as lint and Android builds, to Linux.
- See how long your macOS jobs wait with [mac-wait](https://github.com/xenobox-dev/mac-wait), a free read-only script.

[The full guide](https://docs.xenobox.dev/guides/macos-job-not-acquired?utm_source=github) has each fix in detail.
