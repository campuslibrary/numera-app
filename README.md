# Numera download page

The Android download page for Numera. It is a plain static site: no build step, no GitHub Action, and no other repository pushes changes into it.

## How the latest APK is found

On every visit, `index.html` asks the GitHub API for the latest release of the repository named in `REPO`, and links the button to the first `.apk` file attached to it. Publish a new release there and the page shows it, with no edit here.

- Drafts and pre-releases are ignored.
- The tag should look like `v0.28`, so the version and the "Update" button compare correctly.
- The release repository must be public.
- GitHub limits anonymous API calls to 60 per hour per IP address. If the call fails, the button opens the releases page instead.

To read releases from a different repository, change `REPO` near the bottom of `index.html`.

## Publishing with GitHub Pages

In the repository settings, open **Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.

## Keep in mind

The "Open Numera" button uses the address `campuslibrary.github.io/numera-app/`, and `com.sleepyhead.numera` as the app ID. The installed app has to recognise that address. If the button does nothing, the APK needs to be rebuilt to accept this address.
