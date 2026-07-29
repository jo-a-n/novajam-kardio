# PR screenshots

This branch is **not** part of the source tree. It holds only images, so
that pull request descriptions can link to before/after evidence without
committing binaries to `main`.

It shares no history with `main` and must never be merged.

`vercel.json` disables Vercel deployments for this branch — otherwise the
Git integration tries to build it and fails with "No Next.js version
detected", since there is no application here to build.

Safe to delete once the referencing pull requests are closed. Doing so
will break the images embedded in those descriptions.
