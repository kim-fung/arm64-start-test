# Windows Arm64 start test

This GitHub action installs the Windows app you built on GitHub's own Arm64 machine, starts it and saves a picture. It fails when the app is missing, doesn't start or isn't really Arm64.

## Use it

Copy this job into the workflow that builds your app, and change the two marked lines:

```yaml
  start-test:
    needs: build                  # yours: the name of your build job
    runs-on: windows-11-arm
    permissions:
      contents: read
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: MyApp-win-arm64   # yours: the name in your upload step
          path: app
      - uses: kim-fung/arm64-start-test@v1
        with:
          path: app
```

The upload can be an app folder, an installer, a ZIP or a 7z file. For a command-line app, add `window: 'false'` and `arguments: --version`.

**It runs your installer and your app.** Use it only for something you built or trust, on a machine from GitHub.

[All settings, what it checks and how we tested it](https://github.com/kim-fung/portwright/blob/main/docs/start-test.md)

## Where the code is

This is a short way to use the start test in [Portwright](https://github.com/kim-fung/portwright/tree/main/smoke), a free tool that finds the smallest change your Windows app needs to run on Arm64. Please [report problems there](https://github.com/kim-fung/portwright/issues).