# DizeLint

[**Try DizeLint in your browser**](https://orxanmammadov.github.io/dizelint/) · [Download for offline use](https://github.com/orxanmammadov/dizelint/raw/refs/heads/main/index.html) · [Türkçe](README.tr.md) · [Contributing](CONTRIBUTING.md)

Find broken variables and missing keys in translated JSON, JavaScript, TypeScript, Flutter ARB, Android XML, PHP and YAML files before a release. Review suggested edits in your browser, or check a set of catalogs in CI. Both use the same JavaScript engine.

For example, translating `{{city}}` as `{{şehir}}` breaks the connection to the application. Moving a percent sign from `{percent}%` to `%{percent}` is fine. DizeLint flags the first change and accepts the second.

[![DizeLint showing the progress of two languages and proposing a variable correction](preview.png)](https://orxanmammadov.github.io/dizelint/)

## Check a GitHub project

Open the page, choose **GitHub project** and enter an address such as `github.com/owner/name`. DizeLint lists every language of the project with its progress and its broken texts, without a clone or an installation. For a very large project, add its language folder, as in `github.com/owner/name/tree/main/locales`.

**Show on GitHub** opens the line of a finding. **Report for the project** writes the broken translations as Markdown with a link to each line, for you to review and send. Ask someone who speaks the language, and read the contribution guide first. Many projects translate on Weblate or Crowdin and want corrections there.

This works for public projects only and is the only part of the page that uses the network. It asks GitHub for file names and texts of the project. Your own files are not sent. GitHub allows 60 requests per hour without signing in, and opening a project takes two or more. Add `#owner/name` to the address of the page to open a project directly.

## Try it offline

Download [index.html](index.html), save it locally and open it in a recent browser. The sample has a finished Azerbaijani translation and a Turkish one with five intentional findings. Switch to English with **EN**. Try **Apply suggestion**, then **Undo**.

### See every language at once

Choose **Open folder**, or drop a folder or several files on the page. DizeLint pairs them by name, as described in [Check a whole folder](#check-a-whole-folder), and shows a card for each language. The percentage is the share of source messages that have a translation without errors that differs from the source, apart from names and short labels. It does not judge the wording.

Select a card to review that language. A dot marks changes that you have not downloaded. Files that a language lacks are listed as new, so you can write and download them. Undo works separately for each file. **Report** covers all languages and can serve as a CLI baseline when the paths match. Every supported file type opens on the page. Edits keep the layout, quotes and comments of the file. A value that is code, or shared by several keys, has to be changed by hand, and in all types except JSON and ARB so does removing a key.

### Compare two files

Drop a reference file on **Source** and another on **Translation**, or use the pencil buttons to paste text. Review each finding. **Download translation** saves the current target as a new file. **Report** exports the findings, including possible replacement strings. Check reports for private content before sharing them.

Files stay in memory. The page includes its fonts and scripts, uses the network only when you open a GitHub project, and has a 5 MB per-file limit. Close the tab to discard edits. The editor keeps up to twelve undo steps.

## Check a pull request with GitHub Actions

Use this workflow in a repository with two or more catalogs. Adjust the paths to match your project. The action includes its dependencies. It does not install or run code from the repository it reviews.

```yaml
name: Review translations
on: pull_request
permissions:
  contents: read
jobs:
  translations:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1
        with:
          persist-credentials: false
      - uses: orxanmammadov/dizelint@v0.14.0
        with:
          source: locales/en.json
          targets: |
            locales/tr.json
            locales/az.json
```

To check every language in a folder, replace `source` and `targets` with `directory`. New translations are then picked up without editing the workflow. Set `source-language` if the reference is not English.

```yaml
        with:
          directory: locales
```

The action checks existing translations by default. Variable mismatches, invalid ICU, blank strings and changed types fail the check. Use `coverage: 'true'` to require missing keys and flag extra ones and untranslated text. Each run adds a table of languages to its summary page. Set `summary: 'false'` to leave it out. Use `syntax: icu` or `syntax: simple` to override automatic detection.

### Spot text left in the original language

A translated plural can preserve its variables and still show **all 5 koltuk**. The new action and standalone reviewer compare words next to `#` and multi-word fragments within the same ICU case. The warning points to the key and branch. Review it with a speaker of the language. Product names and shared vocabulary can be intentional. Set `copied: 'false'` to disable these warnings.

Run the same check locally with Node.js 20+ and the bundled [review.cjs](review.cjs). Use paths relative to your project root, one argument per file, or a single folder.

```sh
node review.cjs examples/en.json examples/az.json
node review.cjs examples
```

This reviewer does not need an npm install. The offline HTML editor and the original CLI still focus on structural checks. The branch heuristic cannot identify every untranslated word or validate meaning.

## Check files in a terminal

Use Node.js 20 or newer. From a checkout of this repository, run

```sh
npm ci
npm test
node bin/dizelint.js examples/en.json examples/az.json
node bin/dizelint.js examples/en.json examples/tr.json --only placeholder,icu
node bin/dizelint.js examples
```

The first comparison passes. The second finds two variable problems and returns exit code 1. The third checks every translation in the folder. To use the CLI from other directories, run `npm link` in your checkout or install an archive built with `npm pack`.

```text
dizelint [--syntax auto|simple|icu|laravel] [--only RULES] [--strict] [--locale TAG]
         [--format text|json|github|table|markdown] [--fix] [--baseline REPORT.json]
         [--config FILE] SOURCE TARGET [MORE ...]

dizelint [options] [--source-language TAG] [--ignore PATTERN] FOLDER [MORE_FOLDERS ...]
```

### Check a whole folder

`dizelint locales` finds the English catalogs below `locales` and compares each with its translations. It recognizes

- one file per language, `en.json` and `tr.json`, also `app_en.json` and `app_tr.json`, or `enUS.ts` and `trTR.ts`
- one folder per language, `en/common.json` and `tr/common.json`, at any depth
- a language inside the file name, `en.common.json` or `messages.en.json`

With one folder per language, a file that a language lacks entirely is reported as one `missing` finding. Use `--source-language de` when the reference is not English. Hidden folders, `node_modules` and symbolic links are skipped. Composer's `vendor` folder is skipped too, while Laravel's `lang/vendor` is checked. Files with an unknown language code and PHP or JavaScript files that hold no catalog are named on standard error. Only translations with findings are listed, followed by a total. A folder without any pair is an error, so a wrong path cannot pass unnoticed.

| Rule | Checks |
| --- | --- |
| `duplicate` | A key written twice, so its first text is lost. A warning if both texts are equal |
| `placeholder` | Lost, added or renamed variables and changed ICU selectors |
| `icu` | Invalid ICU syntax on either side of a compared message |
| `missing` | Absent source keys in the translation |
| `blank` | Empty or whitespace-only translations of nonempty messages |
| `type` | A change of JSON type, including an object becoming an array |
| `extra` | Target-only keys, reported as warnings |
| `tag` | Lost, added or unclosed markup such as `<b>` or `<0>`, reported as warnings |
| `plural` | A plural form the target language needs, such as Polish `_many`, reported as warnings |
| `untranslated` | Text that still equals the source, reported as a warning |

Use `--only placeholder,icu` for incomplete locales. An unreadable catalog does not stop the others from being checked, and the exit code is still 2. Exit codes are **0** for a pass, **1** for findings that fail the check and **2** for bad arguments, unreadable files or invalid input. Warnings fail only with `--strict`. GitHub annotations point at the target key or the nearest existing parent for a missing key. Source ICU errors point at the source.

### Correct renamed variables

`dizelint locales --fix` replaces a variable when a message lacks exactly one and has exactly one unknown, for example `{şehir}` instead of `{city}`. Several variables are replaced when they differ only in case, `-` or `_`, such as `{filtertype}` instead of `{filterType}`. Only the variable changes. Quotes, comments and layout stay as they are. Findings hidden by `--only` or a baseline stay untouched. Everything else needs a translator and is still reported. It works for every file type. In Laravel files a suffix cannot be told apart from an unknown name, so `:adın` becomes `:name` and the suffix has to be added again. Commit your work first and review the difference.

### Compare languages

```text
$ dizelint examples --format table
Language          Ready             Errors  Untranslated
Turkish (tr)      ███████░░░   77%       4             0
Azerbaijani (az)  ██████████  100%       0             0
```

**Ready** is the share of source messages that have a translation without errors that differs from the source, apart from names and short labels. `--format markdown` prints the same table for a pull request. The table always covers all rules, while `--only` and `--baseline` decide the exit code.

### Plural keys

Catalogs with one key per plural form (`day_one`, `day_other`, or nested `one` and `other`) follow the rules of the target language. Japanese does not need `day_one`, and a Russian `day_few` is compared with the source's `day_other`. A translation may write "one day" without `{{count}}` only where that form covers a single number. In Russian, `one` also means 21, so the variable must stay.

### Text left in the source language

`untranslated` reports a translation that equals its source when it contains at least two ordinary lowercase words, such as "Forgot your password?". Names and short labels such as "Email", "QR Code" or "Save changes" can be the same on purpose and are not reported. The rule needs to know both languages and skips variants of one language, such as `en` and `en-GB`.

The language comes from the file name or its folder, for example `tr.json`, `messages.az.json` or `locales/pt_BR/common.json`. Set `--locale` when the path does not say it.

### JavaScript and TypeScript files

Files such as `locales/en.ts` that contain `export default { … }`, `module.exports = { … }` or a single exported object are read as data. DizeLint never runs them. Types, comments, constants from the same file, spreads, joined strings and `defineX({ … })` are understood. A value that needs JavaScript to compute, such as a function, an import or a template with `${…}`, only has to exist. If an object spreads something from another file, its missing and extra keys are not reported.

### PHP language files

Files such as `lang/en/auth.php` that contain `return [ … ];` are read as data. DizeLint never runs PHP. Strings, joined strings, numbers and nested arrays are understood. A value that needs PHP to compute, such as `env('NAME')`, only has to exist.

Laravel's `:name` variables are compared without regard to case, order or repetition, because `:name`, `:Name` and `:NAME` print the same value. Suffixes such as `:nameın` keep working in Laravel and are accepted. Use `--syntax laravel` for Laravel's JSON files, where a colon could otherwise be plain text.

### Flutter ARB files

Files ending in `.arb` work everywhere, including the browser page and `--fix`.

- Keys that start with `@`, such as `@title`, describe a message and are not compared.
- A `@@locale` that contradicts the file name is an error, because Flutter refuses to build with it.

In `.arb` and all other ICU messages, a language may use only the plural branches it needs. `{n, plural, =1 {one day} other {# days}}` may become `{n} gün`, but dropping the printed number is an error.

### Android resources

`values/strings.xml` is compared with `values-tr/strings.xml`, `values-pt-rBR/strings.xml` or `values-b+sr+Latn/strings.xml`, in every module of a project. The `values` folder is taken as English. Set `--source-language` if it is not.

- `<string>`, `<plurals>` and `<string-array>` are checked. Other resources, `translatable="false"` and folders such as `values-night` are left out.
- Variables such as `%1$s` and `%,d` may move and repeat. A plural form for a single number may leave the number out.
- Android shows the `values` text when a translation is missing. Use `--only placeholder,type,blank,plural,tag` to look for broken translations first.

### YAML files

Files ending in `.yml` or `.yaml` are read as Rails, Symfony, vue-i18n and similar catalogs.

- A language at the top, as in Rails (`tr:`), is not part of the keys. A Turkish file that still starts with `en:` is an error, because Rails would ignore its messages.
- One text may stand in for a nested `one` and `other`, and the reverse. Each text must keep the variables.
- `%{name}` and `%name%` are variables. Symfony choices such as `{0} None|{1} One|]1,Inf[ %count%` may differ in number.
- Values are compared as text, so `yes` and `'yes'` are the same. A key without a value is a blank translation. Aliases and merge keys work.
- Date formats such as `%d %B %Y` may differ.

### Keep settings in a file

Put `dizelint.config.json` in the folder where you run the command, then run `dizelint` without arguments.

```json
{
  "folders": ["lang", "resources/js/locales"],
  "sourceLanguage": "en",
  "ignore": ["lang/vendor", "**/drafts/*.json"],
  "only": ["placeholder", "icu", "tag"],
  "strict": true
}
```

`syntax` and `baseline` can be set too. Command line options win over the file, and `--ignore` adds to its list. A pattern without a slash matches a file or folder name anywhere. Other patterns match the path as DizeLint prints it. An unknown setting is an error, so typos cannot disable a check. The GitHub Action does not read this file. It has its own `ignore` input.

### Introduce checks to a project with existing issues

Save a report once. This first command still exits with 1 when it finds errors.

```sh
dizelint en.json tr.json az.json --format json > accepted.json
dizelint en.json tr.json az.json --baseline accepted.json --format github
```

Keep the same relative file names. Baseline matching uses the file pair, JSON Pointer, rule, types and token differences. Moving a line is harmless. A different missing variable is reported. Periodically regenerate and review the full baseline to retire fixed entries. Do not regenerate it in the same job that checks changes.

### Use as a library

```js
import { check } from './lib/check.js';

const result = check('{"greeting":"Hi {name}"}', '{"greeting":"Selam {ad}"}');
console.log(result.issues[0].suggestion); // Selam {name}
```

Pass `{ format: 'arb' }`, `{ format: 'js' }`, `{ format: 'php' }`, `{ format: 'xml' }` or `{ format: 'yaml' }` as the third argument for other files. Inputs are UTF-8 JSON or ARB objects, PHP arrays, Android resources or YAML mappings, nested up to 100 levels. Each issue includes a typed path, a JSON Pointer and one-based line numbers. The checked count tracks source leaves, counting a type mismatch once and skipping that subtree. Extra subtrees yield one warning each.

## Scope and trade-offs

- **Auto** selects ICU when either side contains a typed ICU argument. Otherwise **simple** recognizes common brace forms, including `{{name}}`, `{0}` and `{name}`, a subset of printf slots such as `%s`, `%d` and `%2$s`, Go's `%[2]s` and `%v`, Python's `%(name)s` and formatted .NET slots such as `{0:N2}` (the format itself may change). A percentage followed by a suffix, as in Turkish `%50si`, is left alone. It checks repeated variables and allows named arguments to move. Literal code examples may need manual review.
- **ICU** uses FormatJS and compares argument names and types, select labels, plural offsets and exact-number branches. It allows language-specific plural categories. The comparison is across the whole message. It does not validate each branch separately, number styles or the placement of `#`.
- The checker does not judge meaning or translate text. Tags are compared by name, without their attributes. Check suggested replacements in the application. Only simple tokens with one clear replacement receive suggestions.

## Build and license

Run `npm run build` to regenerate the standalone page, action bundle and dependency notices. This project's [CI](.github/workflows/ci.yml) checks its own English and Turkish interface catalogs.

[MIT](LICENSE) · [Third-party notices and font licenses](THIRD_PARTY.txt)
