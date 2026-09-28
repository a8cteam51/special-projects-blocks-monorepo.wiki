## Do you ACTUALLY Need a New Block?

Take a moment before creating a new block, do you actually need it? Could you create what's needed using core tools, or an existing plugin? Consider:

* A vetted third-party plugin, see [THIRD-PARTY-BLOCKS.md](https://github.com/a8cteam51/special-projects-blocks-monorepo/blob/trunk/THIRD-PARTY-BLOCKS.md).
* Patterns.
* The Block Bindings API.
* The Interactivity API.

This list is sure to grow. The gold standard for any block development, is simply not creating a new block. We reduce our maintenance burden and overall reliance on developed code if we make use of the tools that already exist.

[Here's a fantastic article on how to extend existing blocks.](https://developer.wordpress.org/news/2024/08/15/how-to-extend-a-wordpress-block/)

If you considered your options carefully, and you've chosen to create a new block for the monorepo, there's some steps and rules you'll need to follow.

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

From the monorepo root, run:

```sh
npm run new-block -- plugin-slug "Block Title"
```

Add `--dynamic` for a server-rendered (PHP `render.php`) block. This wraps [@wordpress/create-block](https://www.npmjs.com/package/@wordpress/create-block) with the `a8csp` namespace and applies all of our conventions for you: the matching `plugin-slug/plugin-slug.php` entry file, the plugin header (author, Update URI, GPL license, text domain), the self-update class and its wiring, a non-boilerplate `readme.txt`, and a `CHANGELOG.md`.

The repo's [CONTRIBUTING.md](https://github.com/a8cteam51/special-projects-blocks-monorepo/blob/trunk/CONTRIBUTING.md#creating-a-new-block) is the canonical, always-current guide — refer to it if this page and the repo ever disagree.

Note: All block namespacing should be `a8csp`, please keep your blocks project agnostic, that means do not include project data, naming, or specific styling in your block.

## Development Notes.

> `npm run new-block` already applies the mechanical conventions below (namespace, entry filename, `CHANGELOG.md`, plugin header, self-update). They're documented here so you understand them, and for hand-built or older blocks.

- `composer i` on the repo root to pull in our custom WPCS standards.
- Each folder at the repo root is an individual block plugin. We have a build script that turns these into releases for users to install on a single plugin basis. 
- Ensure your plugin entry filename matches your plugin folder name. e.g `plugin-slug/plugin-slug.php`
- Use 1 block plugin per block. The only exception to this is with block dependencies, e.g a tabs block that uses a container block, and then child blocks for content wrapping.
- Use `a8csp` for all namespacing.
- Add a `CHANGELOG.md` file to your block plugins root.
- Keep your block project agnostic.
- Blocks in this monorepo should represent wireframes in terms of styling. They should appear as non-broken in the latest `twenty-XYZ` theme, but otherwise all styling for the block should be kept to an absolute minimum in the block itself.
- If you're adding styling options as controls to the block, this is acceptable (e.g text colour controls), but keep written styles to an absolute minimum. Structural only.
- Style your blocks more thoroughly from within your main project. [You can use block stylesheets to accomplish this in a granular, performant way.](https://developer.wordpress.org/themes/features/block-stylesheets/)
- Add PHP filters to your block generously, if it is PHP rendered. Think about the next developer who might use this block in their project.
- Ensure your plugin description, and block description `block.json` is verbose and clear. We will re-use these in automated tooling.
- Add a `screenshot.png` to the root of your block plugin. This should be 1200x800px (width by height) and show your block as it appears in your project. Try to make it clear the blocks purpose. This will be used in automated tooling.

## Auto Updater.

> If you scaffolded with `npm run new-block`, auto-updates are already wired up — the Update URI and the self-update class below are added for you. This section is for reference, or for adding auto-updates to an older block by hand.

### Update URI.

Add the Update URI to the plugin's entry PHP file header in the format `Update URI: https://opsoasis.wpspecialprojects.com/{plugin-slug}/`. 

For example: `Update URI: https://opsoasis.wpspecialprojects.com/dynamic-table-of-contents/`


### Auto Update Class.

This repo includes an auto-update class in the `/.utilities/` folder. Copy this into your plugin inside a `/classes/` folder at the plugin root. You should then add the following code to your plugin's entry PHP file:

```php
// If no other WPCOMSP Block Plugin added the self update class, add it.
if ( ! class_exists( 'WPCOMSP_Blocks_Self_Update' ) ) {
	require __DIR__ . '/classes/class-wpcomsp-blocks-self-update.php';

	$wpcomsp_blocks_self_update = WPCOMSP_Blocks_Self_Update::get_instance();
	$wpcomsp_blocks_self_update->hooks();
}

/**
 * Setup auto-updates for this plugin from our monorepo.
 * Done in an anonymous function for simplicity in making this a drop-in snippet.
 *
 * @param array $blocks Array of plugin files.
 *
 * @return array
 */
add_filter(
	'wpcomsp_installed_blocks',
	function ( $blocks ) {
		$plugin_data = get_plugin_data( __FILE__ );

		// Add the plugin slug here to enable autoupdates.
		$blocks[] = 'dynamic-table-of-contents';

		return $blocks;
	}
);
```

Be sure to replace `'dynamic-table-of-contents'` with your own plugins slug. In doing this we create an auto-updater that works even if a site has multiple monorepo blocks installed.

## Code Standards.

This repo uses branch protection. Anything on PR to the `trunk` branch will be subject to review. Please ensure you test your PR with the following:

1. Your PR should represent a single block plugin, block dependencies are the only exception to this.
2. Your PR should be tested with PHPCS + WPCS, we use WordPress-Extra as the main standard and include a few extra standards via the `phpcs.xml` file in the project root.
3. Your PR should be linted using the tools provided by [@wordpress/scripts](https://www.npmjs.com/package/@wordpress/scripts), this includes tools for formatting JS/CSS and linting JS/CSS
