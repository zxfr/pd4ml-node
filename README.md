# pd4ml — PD4ML for Node.js

HTML and CSS to **PDF**, **PDF/A**, **PDF/UA**, **PDF/X**, **ZUGFeRD/Factur-X**, **DOCX**, **RTF**, **Markdown** and page
**images**, with the full public [PD4ML](https://pd4ml.com) API (Java package `com.pd4ml`)
available to Node.js applications. New converters use PD4ML's **v42 layout engine** by default.

```
npm install pd4ml
```

The package is on npm (<https://www.npmjs.com/package/pd4ml>); its contents and releases are also
on GitHub (<https://github.com/zxfr/pd4ml-node>).

```js
const { PD4ML, PageSize, PageMargins, Units, PdfSpec } = require('pd4ml');

const pd = new PD4ML();                                     // v42 layout engine
pd.setPageSize(PageSize.A4);
pd.setPageMargins(new PageMargins(15, 15, 15, 15, Units.MM));
pd.readHTML('invoice.html');                                // a path, URL or Buffer
pd.writePDF('invoice.pdf', PdfSpec.PDFA_3B);                // a path, fd or stream; no target: a Buffer
```

The first use downloads a PD4ML build (see *Installation* below). TypeScript
declarations of the whole API are included.

## Requirements

- Node.js 18 or later.
- Java 8 or later (17 or 21 recommended), found through `PD4ML_JAVA`, `JAVA_HOME` or the `PATH`.

## Installation

The package contains the Node module only; PD4ML itself comes from the PD4ML Maven repository
(<https://pd4ml.com/maven2>):

- **Automatically.** If no PD4ML build is installed or configured, the first use of PD4ML
  downloads the default build, with the Bouncy Castle jars (for encryption and signing).
  Every file is verified against its SHA-1 checksum and stored in a per-user cache directory
  (`%LOCALAPPDATA%\pd4ml-node`, `~/.cache/pd4ml-node`, or `PD4ML_HOME`).
- **Ahead of time**, better for servers and container images: `npx pd4ml install`. Run it again
  to update to a newer release. `npx pd4ml install --rhino` also downloads Mozilla Rhino, which
  the JavaScript of documents runs on; later installs keep it (`--no-rhino`: without it).

The default build is the most recent PD4ML release from 4.2.0 on: the 4.2 API below
(`readEML()`, `addAllowedResourceLocation()`, the DOM API, ...) needs PD4ML 4.2, which the
4.1.x releases do not have.

`PD4ML_AUTO_INSTALL=0` turns the automatic download off. `npx pd4ml list` shows the available
versions, `npx pd4ml install 4.1.2` installs a specific one, and `PD4ML_CLASSPATH` /
`PD4ML_CLASSPATH_FILE` point the module at any other build.

## How it works

PD4ML runs in a small Java bridge process started on first use, one per Node process (or one
shared server: `npx pd4ml serve`, `PD4ML_BRIDGE=tcp://127.0.0.1:8723`). The API is synchronous:
`pd.writePDF()` returns the PDF. Like any CPU-bound call, a conversion blocks the event loop
while it runs; servers under concurrent load convert in worker threads.

- Java methods keep their Java names; the PD4ML classes are exported under their own names
  (`PageSize.A4`, `new PageMargins(...)`, `PdfSpec.getInstance('pdf/a-2b')`), any other Java class
  through `Java.type(name)`.
- Helpers on Java objects start with `$`: `$get(field)`, `$set(field, value)`, `$class`, `$enum`.
- `Java.float(10)` passes a number as a Java float; Java's `byte[]` is a `Buffer`.
- Java exceptions are `JavaError`s (`e.isInstanceOf('java.io.IOException')`).

With PD4ML 4.2, `readEML()`/`readMHT()` convert e-mail messages and saved web pages (DMS and UA
editions),
`addAllowedResourceLocation()` restricts what untrusted HTML can load, and the DOM API
(`pd.getDocument()`, `pd.layout()`; v42 engine, DMS and UA editions) changes the parsed document
before conversion, with Java lists as JavaScript arrays (`doc.querySelectorAll('td')`). See the
guide, sections 5.19-5.21.

With PD4ML 4.3.0, `pd.enableJavaScript(true)` runs the scripts of a document before it is laid
out (v42 engine, on Mozilla Rhino; DMS and UA editions; `pd.getJavaScriptMessages()`), and the
engine `'chrome'` takes the layout from a headless Chrome, Chromium or Edge
(`new PD4ML({ engine: 'chrome' })`, `pd.isEngineAvailable('chrome')`). Both need a jar beside
PD4ML on the classpath: Mozilla Rhino (`npx pd4ml install --rhino`, or `rhino-1.7.15.jar` from
Maven Central) and `pd4ml-chrome-<version>.jar` from the PD4ML download. `pd.writePDF('print.pdf', PdfSpec.PDFX_4)` writes PDF/X-4, PDF/X-3 or
PDF/X-1a for commercial printing (PD4ML 4.3.0, UA edition). See the guide, sections 2.4, 5.8,
5.22 and 5.23.

## Command line

```
npx pd4ml convert page.html page.pdf [--spec pdf/a-2b] [--engine v40|chrome] [--javascript]    # also .docx, .rtf, .png
npx pd4ml version
```

## Documentation

- **User guide**: [docs/guide.md](docs/guide.md) — prerequisites, installation, how it works,
  use cases with code, tips, troubleshooting.
- **API reference**: [docs/api.md](docs/api.md) — every class and method, generated from PD4ML.
- **A complete application**: [pd4ml-jodit](https://www.npmjs.com/package/pd4ml-jodit) is built on this
  package: a visual HTML editor (Jodit) in the browser, with an Express server that converts the
  document to PDF, DOCX, RTF or Markdown, shows a page preview and saves HTML templates. See its
  [guide](https://pd4ml.com/docs/integrations/pd4ml-visual-document-editor.html) and
  [how it is built](https://github.com/zxfr/pd4ml-jodit/blob/main/BUILDING.md).
- The PD4ML manual: <https://pd4ml.com/docs/>.
- Licensing: without a license, PD4ML runs in evaluation mode and watermarks its output. See
  <https://pd4ml.com/docs/#3.-licensing>.

