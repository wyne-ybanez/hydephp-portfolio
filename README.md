# HydePHP Portfolio

I've wanted to rewrite my Next.js portfolio into PHP for a long while.

This portfolio is built with HydePHP v2. See the documentation and learn more at https://hydephp.com/docs/2.x

&nbsp;

## Requirements

- PHP 8.2 or later (8.4 recommended, as 8.5 shows deprecation notices from a dependency)
- Composer
- Node.js 20.19+ or 22.12+ (needed by Vite 7)

&nbsp;

## Getting Started - Run locally

> See [Installation Guide](https://hydephp.com/docs/2.x/installation) and [Getting Started](https://hydephp.com/docs/2.x/getting-started) for the full details.

1. `composer install && npm install`

2. `cp .env.example .env` - obviously write into your .env as suits you

3. `npm run build` - compiles the CSS and JavaScript

4. `php hyde serve`

Go to `localhost:8080`

To see style changes update live while you work, use `php hyde serve --vite` instead.

&nbsp;

## Production

1. Set `SITE_URL` in your `.env` to the live address, for example `https://username.github.io/hydephp-portfolio`

2. Build the assets and the site in one go: `php hyde build --vite`

The finished site is saved in the `_site` directory.

&nbsp;

## Features

### Built-in Frontend

- Hyde comes with a TailwindCSS v4 starter kit, so you can start making content right away.
- The starter kit is fully responsive, has a dark mode theme, and is customizable.
- The frontend is accessible to screen-readers and rich with semantic HTML and microdata.
- Hyde also fills in and creates content like navigation menus and sidebars automatically.

### Asset Managing

- Assets are compiled with [Vite](https://vite.dev), which replaces Laravel Mix from Hyde v1.
- The source files are `resources/assets/app.css` and `resources/assets/app.js`. The compiled files are saved in `_media`.
- Hyde ships with precompiled and minified TailwindCSS styles in `_media/app.css`, including base styles from [HydeFront](https://github.com/hydephp/hydefront).
- If you change the Tailwind config, or add new Tailwind classes in Blade files, run `npm run build` to recompile the styles.

| Command                 | Description                                         |
| ----------------------- | --------------------------------------------------- |
| `npm run build`         | Compile the assets                                  |
| `npm run dev`           | Start the Vite dev server                           |
| `php hyde serve --vite` | Run the local site and the Vite dev server together |
| `php hyde build --vite` | Compile the assets, then build the site             |

&nbsp;

## Framework expectations

- After you run the `php hyde build` command to compile your static site, it will save your HTML files in the `_site` directory.
- Hyde Documentation pages are files stored in the `_docs` directory
- The filename is used as the filename for the compiled HTML
- Filenames should use `kebab-case-name` format, followed by the appropriate extension
- Files prefixed with `_underscores` are ignored by Hyde

&nbsp;

## Shortcut Commands

You can scaffold pages with blade files using the `php hyde make:page --blade` command.

Examples:

```bash
php hyde make:page "Page Title" --type="docs"

php hyde make:post

php hyde make:page --blade
```

| Argument/Option   | Description                                                                |
| ----------------- | -------------------------------------------------------------------------- |
| `title`           | The name of the page file to create. Will be used to generate the filename |
| `--type=markdown` | The type of page to create (`markdown`, `blade`, or `docs`)                |
| `--blade`         | Create a Blade page                                                        |
| `--docs`          | Create a Documentation page                                                |
| `--force`         | Overwrite any existing files                                               |

&nbsp;

## Useful Info

Once installed, you can access the HydeCLI from the project root using the hyde command.

```bash
php hyde list   # Show all available commands
php hyde debug  # Show version and project details
```

Creating static websites with HydePHP is incredibly easy. First you need some content. You can just drop Markdown files in any of the source directories, or let Hyde scaffold the files for you using one of the many commands.

```bash
php hyde make:post "My First Post"
php hyde make:page --blade "New Blade Page"
```

Once you have some content, you can run the build command to compile the content into beautiful static HTML.

`php hyde build`

That's it.

&nbsp;

## Advanced

Reveal Hyde components and layouts

```bash
php hyde publish:views components
php hyde publish:views layouts
```

In v2, these let you pick which files to publish. They should then be revealed in `resources/views/vendor/hyde/`

&nbsp;

## Troubleshooting

If something looks off after an update, clear the caches and rebuild:

```bash
composer dump-autoload
php hyde cache:clear
rm app/storage/framework/views/*.php
npm run build
php hyde build
```