# Food Passport Pages publishing

- [唯一正式内测站 / Official Alpha site](https://culipassia.com/)
- [历史静态归档 / Historical snapshot](https://hiyan1118.github.io/tokyofoodpassport.github.io/)
- [Public V0.3 r3 acceptance preview, integrated passports with WebKit offline artwork](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.3-r3/)
- [Public V0.3 r2 acceptance preview, integrated continent passports and offline catalog](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.3-r2/)
- [Public V0.3 acceptance preview, continent passports](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.3-r1/)
- [Public V0.2 r10 final acceptance preview](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-issue4-r10/)
- [Public V0.2 acceptance preview, PR #7 content](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-pr7-r1/)
- [Public V0.2 acceptance preview, Issue #4 revisions 8 and 9](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-issue4-r9/)
- [Public V0.2 acceptance preview, Issue #4 revision 7](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-issue4-r7/)
- [Public V0.2 acceptance preview, 7916a35](https://hiyan1118.github.io/tokyofoodpassport.github.io/preview/v0.2-7916a35/)
- [Source repository](https://github.com/hiyan-khan/tokyo-food-globe)

The last deployed historical Pages snapshot is retained because its original build artifact has expired. This repository no longer publishes independent production updates. The previous workflow is archived under .github/archived-workflows/pages.yml. Current production source and releases are maintained in https://github.com/hiyan-khan/food-passport.

Publish acceptance builds under their own versioned `preview/` directory on GitHub Pages. Pin the source commit, run its tests and data validation, and copy the tested build into a new directory in the Pages artifact. Preserve the production files and previous preview directories. Share the public `github.io` URL after checking anonymous access and the loaded catalog version.

The historical workflow is disabled. Existing preview URLs are retained for historical acceptance and rollback evidence.
