# Next.js + next-intl template

A Next.js app translated with next-intl in English, French and Spanish: localized routes, metadata, sitemap and robots.txt. Intlayer reads the same JSON files to fill the missing translations.

[Tutorial](https://intlayer.org/blog/nextjs-internationalization-using-next-intl) · [Use next-intl with Intlayer](https://intlayer.org/blog/intlayer-with-next-intl) · [Intlayer on GitHub](https://github.com/aymericzip/intlayer)

## Get started

```sh
git clone https://github.com/aymericzip/next-intl-template.git my-app
cd my-app
npm install
npm run dev
```

Open <http://localhost:3000>.

## Make it yours

| To                                  | Do this                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| Change a text                       | Edit the JSON files of [`locales`](./locales)                                        |
| Translate missing texts             | `npx intlayer fill` ([AI provider setup](https://intlayer.org/doc/concept/cli/fill)) |
| Change the languages Intlayer fills | Edit `locales` in [`intlayer.config.ts`](./intlayer.config.ts)                       |

## Why add Intlayer

- You keep your next-intl code and your JSON files.
- Missing translations are filled by the AI provider you choose, with your own key.
- The [compatibility adapter](https://intlayer.org/doc/compatibility/next-intl) can later run the next-intl API on Intlayer, without rewriting your components.

[Read more about Intlayer](https://intlayer.org/doc/why)

## Going further

- [Tutorial: Next.js with next-intl](https://intlayer.org/blog/nextjs-internationalization-using-next-intl)
- [Migrate from next-intl to Intlayer](https://intlayer.org/doc/migration/next-intl)
- [Discord](https://discord.gg/7uxamYVeCk) for questions, [GitHub issues](https://github.com/aymericzip/intlayer/issues) for bugs
