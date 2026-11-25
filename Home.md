# sjhwiki

**sjhwiki** is a CakePHP 5 application for hosting multiple public or private
wikis. Inspired by Wiki.js, it combines a rich-text editor with per-wiki access
controls, revision history, search, protected media uploads, and optional Git
synchronization.

## Highlights

- Public and private wikis with custom roles and granular permissions.
- Rich-text editing with tables, code highlighting, and image uploads.
- Page history, revision restore, hierarchical navigation, and permission-aware
  search.
- Optional push-only Git synchronization for page revisions and media.

## Getting started

See the [README](https://github.com/SteveHouldey/sjhwiki/blob/main/README.md)
for complete browser-based shared-hosting and command-line setup instructions,
configuration, and operational notes.

The command-line setup requires PHP 8.2+, Composer, Node.js, npm, Git, and a
supported database. For production, configure HTTPS, email delivery, private
storage for configuration and uploaded media, and regular backups.

## Development checks

- `composer check` runs the PHP checks and tests. Configure
  `DATABASE_TEST_URL` to use an isolated test database.
- `npm test` runs the frontend tests.

## Important security note

Git synchronization includes private wiki content and revision history. Use a
restricted private Git repository and protect its credentials and local clone.
Uploaded media and the database should also be backed up and kept outside the
public web root.
