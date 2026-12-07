# Food Passport Pages publishing

- [Production site](https://hiyan1118.github.io/tokyofoodpassport.github.io/)
- [Public V0.3 r3 acceptance preview, integrated passports with WebKit offline artwork](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.3-r3/)
- [Public V0.3 r2 acceptance preview, integrated continent passports and offline catalog](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.3-r2/)
- [Public V0.3 acceptance preview, continent passports](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.3-r1/)
- [Public V0.2 r10 final acceptance preview](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-issue4-r10/)
- [Public V0.2 acceptance preview, PR #7 content](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-pr7-r1/)
- [Public V0.2 acceptance preview, Issue #4 revisions 8 and 9](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-issue4-r9/)
- [Public V0.2 acceptance preview, Issue #4 revision 7](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-issue4-r7/)
- [Public V0.2 acceptance preview, 7916a35](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-7916a35/)
- [Source repository](https://github.com/hiyan-khan/tokyo-food-globe)

The Pages workflow publishes the formal site and its historical previews from the source repository. This repository maintains the deployment workflow and serves the resulting build files.

Publish acceptance builds under their own versioned `preview/` directory on GitHub Pages. Pin the source commit, run its tests and data validation, and copy the tested build into a new directory in the Pages artifact. Preserve the production files and previous preview directories. Share the public `github.io` URL after checking anonymous access and the loaded catalog version.

The workflow runs on pushes to this publishing repository's `main` branch and can also be run from the Actions tab.
