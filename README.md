[![Deploy to Electric Book Server and S3](https://github.com/electricbookworks/electric-book/actions/workflows/deploy.yml/badge.svg)](https://github.com/electricbookworks/electric-book/actions/workflows/deploy.yml)

[![Deploy to web server with FTP or SSH](https://github.com/electricbookworks/electric-book/actions/workflows/deploy-ftp-ssh.yml/badge.svg)](https://github.com/electricbookworks/electric-book/actions/workflows/deploy-ftp-ssh.yml)

# The Electric Book template

A Jekyll template for creating books in multiple formats:

- print PDFs for high-end book publishing
- screen PDFs for reading on screen
- a website of books
- epubs for ebook distribution
- [Cordova](https://cordova.apache.org/)-ready files for for Android, Windows and iOS apps
- MS Word outputs for old-school editing.

[Read the guide](https://electricbookworks.github.io/electric-book/) for much more. The guide *is* the template in action as a website. You can also [download PDF and epub versions of the sample book](https://www.dropbox.com/scl/fo/uskmdm77do6s16r4mbwy4/AIrPyibgt3AFLumX-FFzYjk?rlkey=vuyn7dysx5w1d9texgemsioix&st=3nouz3mx&dl=0) that the template generates by default.


## Expertise required

While you do *not* need to be a developer, you do need some technical confidence to make books this way. You should be able to use this if:

- you know how to open the command line (aka Terminal or Command Prompt) and enter commands
- you can read this README and feel like you know what's going on.

It's also highly recommended that you have just enough familiarity with Git version control that you can sync your work with GitHub using [GitHub Desktop](https://desktop.github.com/) (or similar).

If you happen to be a front-end developer with experience using static-site generators and Node, you'll feel right at home.


## Usage

The guidance below will get you started. You will also need to consult the docs for more detail as you create books this way. Those are in the `_docs` folder here, or you can read [the current template docs online](https://electricbookworks.github.io/electric-book/docs/), keeping in mind that your project might not include the latest updates to the template.


### Quick start with GitHub Codespaces

The fastest way to get working is by using GitHub Codespaces. On any repo page on GitHub, look for the 'Code' button, and click through to create a Codespace.

Codespaces will automatically create a virtual machine for you to work on in your browser – no need to install anything on your own computer.


### Setup

The first time you work on this project on your machine, run this at the command line, in the same folder as this README file:

```sh
npm run setup
```

Note that if you're using GitHub Codespaces, you don't need this step: it's done for you automatically.

Now the Electric Book template is ready to use.

### Updating Electric Book Modules

The publicly available [modules package](https://github.com/electricbookworks/electric-book-modules) uses a GitHub repository and tag version approach in the dependencies config to avoid having to use an auth token. This can result in `npm install` not correctly updating this package when changing the version. To make sure `npm` does update to a new version after changing the value, use the following:

```sh
npm run update-modules
```


### List possible commands

Start by entering this at the command line, in the same folder as this README file:

```sh
npm run electric-book
```

That lists available `electric-book` commands and options. You can also use `eb` instead of `electric-book`:

```sh
npm run eb
```

That's shorter, so we'll use that in the commands below.


### Output

The default `output` command serves your project as website:

```sh
npm run eb -- output
```

Note that the `output` command comes after the free-standing ` -- `, including spaces on either side, after `electric-book` or `eb`. (This is [required by npm when parsing the command](https://medium.com/fhinkel/the-curious-case-of-double-dashes-b5e7711698f).)

That is the shortest command, and implies the default `--format` option, `web`.

So the full command for the default web output is actually:

```sh
npm run eb -- output --format web
```

Note that each option, like `--format`, also has a short alias. For `--format`, that's `-f`. (Note that one-letter aliases use a single `-`.) So the command above is the same as:

```sh
npm run eb -- output -f web
```

#### Formats

Unless you really want the web output, you must specify the output format you want. For example, this command will generate a print-PDF version of the book that's in the `book` folder, instead of serving a website:

```sh
npm run eb -- output --format print-pdf --book book
```

Note that the `book` folder is the default, so you don't have to specify it. Here's the same command using short aliases. It outputs the default `book`:

```sh
npm run eb -- output -f print-pdf
```

If you're outputting a book other than the default `book`, you must specify the book folder you want with the `--book` (aka `-b`) option. For example, this will generate a screen PDF of the book that's in the `samples` folder:

```sh
npm run eb -- output -f screen-pdf -b samples
```

Note that when you specify a book with `--book` (or `-b`), any other books in your project will not be generated or processed at all. A useful effect of this is that if you're working on the web version of a specific book and want your website to rebuild faster after each change you make, specify the book you're working on in your output command. For example, if I run this in the default template:

```sh
npm run eb -- output -b samples
```

then the website output will only include the book in the `samples` folder, and *not* the book in the `book` folder (or any other book folders).

#### Translations

The Electric Book template includes a shorter French version of the `samples` book. If you want to output, say, a screen PDF of that French version of the book in `samples`, you add the `--language` option, like this:

```sh
npm run eb -- output --format screen-pdf --book samples --language fr
```

or, using short aliases:

```sh
npm run eb -- output -f screen-pdf -b samples -l fr
```

#### Other options

As mentioned above, the command `npm run eb` will list all available commands and options.

For example, if you want your website to rebuild faster by only rebuilding the files you're working on, add the `--incremental` option (aka `-i`). This particular option doesn't even need a value after the option:

```sh
npm run eb -- output --incremental
```

If you want to enable maths rendering, add the `--mathjax` option:

```sh
npm run eb -- output --format screen-pdf --book samples --mathjax true
```

Note that if maths is already enabled in a project's Jekyll config(s), the output script will detect that, and it isn't necessary to pass `--mathjax true` as well. (This is unlike older versions of the Electric Book output scripts, which did not check Jekyll configs.)

#### Debugging JavaScript

If you want to watch for JavaScript changes and to include a source map for improved debugging, set the `--debugjs` option to `true`:

```sh
npm run eb -- output --debugjs true
```

#### Skipping webpack build

If you have already built the necessary JavaScript and don't want to run webpack for an output, set the `--skipwebpack` option to `true`:

```sh
npm run eb -- output --skipwebpack true
```

### Exporting to Word

To get a Word export of a book, use the `export` command instead of `output`, e.g.:

```sh
npm run eb -- export --book samples --format screen-pdf
```

### Outputting PDFs on macOS

When running a PDF output locally on macOS, you may run into Prince issues because the Node module binary is not executable by default. To make it executable, run the following:

```sh
chmod +x node_modules/prince/prince/lib/prince-books/bin/prince-books
```

### Regression testing

The `test` command runs PDF visual regression tests, comparing your PDF output against a stored canonical PDF to catch unintended layout changes. Tests are configured in `_data/tests.yml`.

Run all configured PDF tests:

```sh
npm run eb -- test
```

Scope to a book, format or language with the usual `-b`, `-f` and `-l` options:

```sh
npm run eb -- test -b samples -f print-pdf -l fr
```

Save the current output as the canonical to compare against in future:

```sh
npm run eb -- test --update -b samples -f print-pdf
```

If the PDF being tested hasn't been built yet, it is built automatically first. Use `-g` to override the pixel-difference threshold (percentage of pixels per page). An HTML report of any differences is written to `_tests/pdf/reports/`.

#### Canonical file storage

Canonical files are too large to commit, so they are stored as assets on a GitHub release in a separate repo. Set both keys under `settings` in `_data/tests.yml`:

```yaml
settings:
  canonical-repo: electricbookworks/electric-book-canonicals
  canonical-release: electric-book
```

`canonical-repo` is the `owner/repo` holding the releases; `canonical-release` is the release tag for this project (one release per project). Grant a Codespace access to the repo by matching it in `.devcontainer/devcontainer.json`.

`--update` uploads the file to that release (via the `gh` CLI) and records its download URL in `_data/tests.yml`. New Codespaces install `gh` automatically; rebuild the container in an existing Codespace to pick it up. Tests then download canonicals from the release using `$GITHUB_TOKEN` (present automatically in Codespaces and CI). Locally, authenticate with `gh auth login`, select `Github.com`, skip SSH public key upload, and select login with web browser. The canonicals repo needs to have at least one commit before you can publish releases to it.

Alternatively to `gh auth login`, export a [GitHub personal access token](https://github.com/settings/tokens) that has read access to the canonicals repo (and write access if you use `--update`) as the `GH_TOKEN` environment variable, e.g. `export GH_TOKEN=ghp_xxxx`. Without the `gh` CLI or write access, `--update` falls back to storing a local canonical in `_tests/pdf/canonical/`.


### Project setup check

The `check` command checks that your project and its books include the folders and files required. It checks this for any books for which there are folders in `_data/works`. To run it, enter this at the command line:

```sh
npm run eb -- check
```

## Automated deployment

The web output of the template can be deployed (often for free) with a service like Netlify. For example, the official template repo's master branch deploys to [electric-book.netlify.app](https://electric-book.netlify.app/), using the Netlify build command `npm run eb -- output --baseurl="" --dontserve=true`.

For more advanced setup with access control and backend APIs and storage, you can use the [Electric Book Server template](https://github.com/electricbookworks/electric-book-server-template), designed to be hosted with Vercel.

Note: the Electric Book template no longer deploys with GitHub Pages by default, because it [now requires](https://github.com/electricbookworks/electric-book/pull/814/) an `npm run eb -- output` build command. It is possible to use GitHub Pages with a [custom GitHub Actions workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#creating-a-custom-github-actions-workflow-to-publish-your-site).

## Dependencies

We recommend using GitHub Codespaces, which sets up dependencies automatically, rather than going to the trouble of setting up the dependencies locally. If you really want to use the Electric Book template on your local computer, you need to have several things installed:

- [Jekyll](https://jekyllrb.com/) (which also requires Ruby and Bundler)
- [Node.js](https://nodejs.org)
- [Gulp](https://gulpjs.com/)
- [GraphicsMagick](http://www.graphicsmagick.org/) (for creating multiformat images)

Optionally, you can also install:

- [PrinceXML](https://www.princexml.com/), required for PDF output. Prince is the only proprietary dependency.
- [Pandoc](https://pandoc.org/) for Word export
- [rsvg-convert](https://community.chocolatey.org/packages/rsvg-convert
) for good SVGs in Word export (this is already installed on most Mac and Linux machines)
- [Cordova](https://cordova.apache.org), [Android Studio](https://developer.android.com/studio), and (on OSX) [XCode](https://developer.apple.com/xcode/) for building ebook apps.

And of course you should:

- work in a good editor like [VS Code](https://code.visualstudio.com/), [Sublime](https://www.sublimetext.com/), [Brackets](https://brackets.io/) or [Atom](https://atom.io/)
- use [Git](https://git-scm.com/) (e.g. with [GitHub Desktop](https://desktop.github.com/)) for version control and collaboration.


## Support

We use this template for our projects at [Electric Book Works](https://electricbookworks.com). If your organisation wants to use this template and needs help, we can provide paid consulting and support.
