# ArabKit

Offline Arabic text and data toolkit. One HTML file, no build, no server, nothing is uploaded.

**Live demo:** https://eyad-tools.github.io/arabkit/

## Tools

- **Clean text**: remove diacritics (tashkeel) and tatweel, normalize letters, convert Arabic-Indic digits, collapse spaces, word and character counts.
- **Numbers to words**: integers up to 15 digits to Arabic words, masculine or feminine, with riyal, dirham or pound wording for cheques and invoices.
- **Hijri converter**: Gregorian to Hijri and back using the browser's Umm al-Qura calendar.
- **Transliteration**: readable Latin text for usernames, slugs and file names.
- **CSV cleaner**: trim, strip diacritics, fix digits, remove duplicate rows, export UTF-8 with BOM so Excel opens Arabic correctly.

## Use

Open the demo, or download `index.html` and open it locally. It works offline.

## Use the functions in your own code

The page exposes `clean`, `words`, `translit`, `parseCSV` and `toCSV` (CommonJS export when loaded in Node). Copy what you need.

## Contributing

Issues and pull requests are welcome: dialect numbers, more currencies, better transliteration rules, tests. Keep it dependency-free.

## License

MIT
