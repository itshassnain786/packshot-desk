# Contributing to Packshot Desk

A good report describes one reproducible issue from a real workflow. Testing a change, clarifying an instruction or translating a guide is welcome. See [TESTING.md](TESTING.md).

## Local setup

Use Node.js 20 or newer and Go 1.24.3 or newer. Development and builds require local files. The Go tool downloads pinned dependencies on the first build. The visual editor has no npm runtime dependencies.

- Edit web/index.html, web/style.css, web/core.js, web/app.js or web/samples.js.
- Run `node tools/bundle.mjs` at the project root. This creates a single offline file in dist, regenerates docs/index.html for GitHub Pages and stages cmd/desktop/app.html for the Windows launcher.
- Open docs/index.html in Chrome or Edge. Use the built-in samples or non-sensitive fixtures.
- Keep regenerated docs/index.html in your change when editing the browser app. Do not hand-edit the generated file.
- The command-line tool lives in cmd/packshot. Use `go run ./cmd/packshot -help` to see available flags.

## Test

```sh
node --test tests/core.test.cjs
go test ./cmd/packshot
go vet ./cmd/packshot
```

Optional browser suite with Python 3.10 or newer in a virtual environment

```sh
python -m pip install playwright
python -m playwright install chromium
node tools/bundle.mjs
python tests/browser.py
```

Set BROWSER_PATH to point to an existing Chromium executable if preferred. The test checks browser output, not a native Windows installation.

## Build the portable editions

Use `sh tools/build.sh` on Linux, macOS or Git Bash. The script regenerates the standalone editor, builds a CLI for the current platform and cross-compiles the Windows x64 launcher and CLI into dist. No code signing is configured. In Windows PowerShell with Go and Node installed you can also run

```powershell
node tools/bundle.mjs
go build -trimpath -ldflags="-H=windowsgui" -o dist/Packshot-Desk.exe ./cmd/desktop
go build -trimpath -o dist/packshot.exe ./cmd/packshot
```

Distribute the license and third-party notices with binaries. Users can open the standalone HTML instead of running the launcher.

## Pull requests

Keep each change focused. Include a short explanation, what you tried, the test results and any remaining limitations. For visual changes add a screenshot using the bundled illustrations. For a bug fix, add a failing case that passes after the fix. Keep customer images, invoices, tokens and private business data out of the repository.

Do not invite people to upload real client photos to public reports. A simple reproduction with the included samples is preferable.
