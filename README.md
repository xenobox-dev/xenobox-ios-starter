# XenoBox iOS starter

A one-screen SwiftUI app with one unit test, for your first XenoBox build in GitHub Actions. No Mac needed.

1. Select **Use this template** and create the repository in your GitHub organization. No organization yet? [Create a free one](https://github.com/organizations/plan).
2. Clone it on your computer (Windows, Linux or macOS).
3. In that folder, paste this into Claude Code, Codex or Cursor:

   ```text
   Read https://docs.xenobox.dev/start.md and get this repository building on XenoBox.
   ```

The agent adds a workflow with `runs-on: xenobox-macos-latest` and opens a pull request. Mac time is $0.03/min, billed by the second.

The Xcode project is generated from `project.yml` on the Mac, so there is no `.xcodeproj` to keep in sync. Docs: https://docs.xenobox.dev
