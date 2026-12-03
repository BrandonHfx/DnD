# Campaign Notes

A static website of tabletop campaign notes, built with [Quartz v4](https://quartz.jzhao.xyz/), a generator that publishes Markdown notes as a website.

## Structure

- `content/`: the campaign notes, organized into folders for areas, characters, equipment, and locations, plus an index page.
- `quartz/`: the Quartz engine.
- `quartz.config.ts` and `quartz.layout.ts`: site settings and page layout.

## Running locally

```bash
npm install
npx quartz build --serve -d docs
```

Then open the local address the command prints.

## Credits

Built on Quartz by Jacky Zhao, released under the MIT license. See `LICENSE.txt`.
