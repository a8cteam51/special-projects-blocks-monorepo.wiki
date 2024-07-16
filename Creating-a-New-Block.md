If you've chosen to create a new block for the monorepo, there's some steps and rules you'll need to follow.

## Cloning the Monorepo Locally.

The monorepo is designed to be cloned into the `/plugins/` folder of any WordPress Install for active development of new blocks. Use your preferred method of cloning to achieve this.

## Activating the Autoloader.

Once you have cloned the repo to your `wp-content/plugins/` folder, you'll see a new plugin `WordPress.com Special Projects Blocks Monorepo Autoloader`, activate this on your install. Your install will now autoload any blocks you're actively working on. "Actively working on" is determined by any block plugins in the monorepo that have a `build` folder present. We do not track this by default, so the assumption is you've built this block via `npm run build` and are ready for testing or development.

TL:DR

1. Clone monorepo into `/plugins/`
1. Activate the `WordPress.com Special Projects Blocks Monorepo Autoloader` plugin.
1. Run `npm i` and `npm run build` in whatever block plugin folder you want to work on.
1. That block plugin will be autoloaded in the background.

## Scaffolding Your Block.

Use [@wordpress/create-block](https://www.npmjs.com/package/@wordpress/create-block) to scaffold your block. If you cloned the entire monorepo locally, you would `cd` into the monorepo root, and then use `npx @wordpress/create-block@latest plugin-slug --namespace wpcomsp` to create your block scaffold.

Note: All block namespacing should be `wpcomsp`, please keep your blocks project agnostic, that means do not include project data, naming, or specific styling in your block.

Note: Add a `CHANGELOG.md` file to your block plugins root. **This is Required for our build processes.**

## Development Notes.

- Use `wpcomsp` for all namespacing.
- Add a `CHANGELOG.md` file to your block plugins root.
- Keep your block project agnostic.
- Blocks in this monorepo should represent wireframes in terms of styling. They should appear as non-broken in the latest `twenty-XYZ` theme, but otherwise all styling for the block should be kept to an absolute minimum in the block itself.
- If you're adding styling options as controls to the block, this is acceptable (e.g text colour controls), but keep written styles to an absolute minimum. Structural only.
- Style your blocks more thoroughly from within your main project. [You can use block stylesheets to accomplish this in a granular, performant way.](https://developer.wordpress.org/themes/features/block-stylesheets/)
- Add PHP filters to your block generously, if it is PHP rendered. Think about the next developer who might use this block in their project.



