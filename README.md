# Purmali

**Purmali** is a content management framework and CMS for building and running websites. It combines a hierarchical content tree, multilingual publishing, filesystem templates and an extensible administration interface called **Skynet**.

- Website: [purmali.com](https://purmali.com)
- Documentation: [docs.purmali.com](https://docs.purmali.com)

## Highlights

- **Shared hosting first.** Installation, updates, backups and background work run from the browser, without SSH, cron or a queue worker. On a VPS or in a container, cron, workers and Redis can be added for more precise timing.
- **Content and publishing.** A resource tree, Markdown editing, per-language drafts, scheduled publishing, revisions, custom fields, SEO controls and redirects.
- **Site building.** Blade templates, chunks, snippets, event handlers and scheduled actions stored as files and editable in the browser with revision history.
- **Administration.** Skynet, built with Vue 3, TypeScript and Inertia: dashboards, roles with granular permissions, an activity log, backups, site transfer and core upgrades from the browser.
- **Extensions.** Core features and extensions use the same public SDK; extensions install from Skynet, from an extension registry or as Composer packages.
- **Databases.** PostgreSQL, MySQL and MongoDB from the same codebase.

## Requirements

- PHP 8.5 with the `intl` extension (`mongodb` for MongoDB).
- PostgreSQL, MySQL or MongoDB.

## Installation

Download a release archive for shared hosting, or create a project with Composer:

```bash
composer create-project purmali/purmali my-site
```

Point the web server at `my-site/public` and open the site to run setup. See [docs.purmali.com](https://docs.purmali.com) for every installation route.

## License

Purmali is free, open-source software released under the [MIT License](LICENSE).
