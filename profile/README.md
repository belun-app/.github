<p align="center"><img src="banner.svg" alt="Belun, the kind old man of Belarusian folk tales, with his staff and sack, next to the words belun.app: free online tools that run in your browser" width="100%"></p>

# belun.app

Free online tools that run in your browser: PDF, images, text, developer tools and calculators
in English and Russian. No account is needed and the files you open stay on your device.
Site: [belun.app](https://belun.app/)

## Open source

| Repository | What it is | npm |
| --- | --- | --- |
| [tool-engines](https://github.com/belun-app/tool-engines) | The logic behind the site's tools: a PDF reader and writer, a ZIP writer, EXIF removal, calculators and converters. TypeScript with no runtime dependencies. | [`@belun-app/tool-engines`](https://www.npmjs.com/package/@belun-app/tool-engines) |
| [pdf-to-docx-browser](https://github.com/belun-app/pdf-to-docx-browser) | PDF to editable Word (.docx) in the browser or in Node, without a server. Headings and tables become native Word structures. | [`pdf-to-docx-browser`](https://www.npmjs.com/package/pdf-to-docx-browser) |
| [amount-in-words-ru](https://github.com/belun-app/amount-in-words-ru) | Сумма прописью: money amounts in Russian words for invoices and contracts. 25 currencies in 6 grammatical cases, with VAT and the way back from words to digits. | [`amount-in-words-ru`](https://www.npmjs.com/package/amount-in-words-ru) |
| [api](https://github.com/belun-app/api) | The small server behind the few tools that need one (DNS lookup, grammar check, webhook bins) and the "Report a problem" form. No request log; `GET /version` names the running commit. | |

Everything here is MIT. The packages are exported from the code that runs on belun.app at the time of each release; 2 of them also carry Adobe font metrics under their own licence (see `THIRD_PARTY_NOTICES.md`).

Found a bug? Open an issue in the matching repository or use "Report a problem" under any tool
on the site. Security reports: see `SECURITY.md` in each repository.
