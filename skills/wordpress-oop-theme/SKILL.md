---
name: wordpress-oop-theme
description: Build or extend classic (PHP-template) WordPress themes that use a namespaced, class-per-responsibility architecture (app/Core, app/Pages, app/PostTypes, app/Classes with Init registries, template-parts, _partials, acf-json, assets) with hardened security and performance. Use when creating a new classic theme, adding a page template, custom post type, REST or AJAX endpoint, Customizer setting, or front-end asset to a theme with this structure, or when reviewing or refactoring one. Not for block (FSE) themes or plugins.
license: MIT
compatibility: Classic PHP WordPress themes. Targets WordPress 6.7+ and PHP 7.4+. Advanced Custom Fields optional.
metadata:
  version: "1.0.0"
---

# WordPress OOP Theme

These are operating instructions for building and extending classic WordPress themes with a namespaced, class-per-responsibility architecture. The structure comes from a production theme. Its security and performance weaknesses have been replaced with the corrected approach in this file. Never reproduce a pattern listed in §10.

Rules marked **MUST** are not optional. When you touch existing code that breaks a MUST rule, fix that code. Do not rewrite files you were not asked to touch. List any violations you saw in them in your final report.

---

## 0. When to apply

Apply this skill when you:

- create a new classic theme;
- add a page template, custom post type, taxonomy behaviour, endpoint, Customizer setting, menu, image size, or script/style to a theme with an `app/` folder of PSR-4 classes and `Init.php` registries;
- review or refactor such a theme.

Do not apply the structure to block themes (where `templates/*.html` is primary), to plugins, or to child themes of third-party themes. For those, apply only §7 (security) and §8 (performance).

**Before writing any code, establish these facts.** Read them from the repository and ask only if they are missing:

| Fact | Where to read it |
|---|---|
| Theme slug and text domain | `style.css` header `Text Domain:` |
| Root PHP namespace | `composer.json` → `autoload.psr-4` |
| Function, handle and constant prefix | existing `define()` calls and function names |
| Whether ACF is used | `acf-json/` exists, or `get_field(` calls |
| CSS build command | `package.json` scripts (e.g. a Tailwind CLI command) |
| Project rules | `AGENTS.md` / `CLAUDE.md`. These override defaults in this file. |

## 1. Placeholders

Examples use these names. Replace them everywhere with the project's own values.

| Placeholder | Meaning | Example uses |
|---|---|---|
| `acme` | theme slug, text domain, prefix | `acme_field()`, handle `acme-events`, cache group `acme`, REST namespace `acme/v1`, image size `acme-card` |
| `Acme` | root PHP namespace | `Acme\Pages\Events` |
| `ACME_` | constant prefix | `ACME_DIR`, `ACME_VERSION` |

When you extend an existing theme, keep its existing option keys, theme-mod keys, handles and meta keys. Renaming them orphans saved data. Use the convention above only for new keys.

## 2. Non-negotiables

1. **Escape late.** Escape every dynamic value at the point of output, with the function that matches its context (§7.1). Data methods return raw data.
2. **Sanitize and validate early.** Run all request input through `wp_unslash()` and then a type-specific sanitizer. Check enumerations against an allowlist and clamp numbers (§7.2).
3. **Nonce plus capability on every state change.** A nonce proves intent, not permission, so pair it with `current_user_can()` (§7.3).
4. **Every REST route has a real `permission_callback` and an `args` schema** (§7.4).
5. **Never interpolate into SQL.** Prefer WP APIs. When `$wpdb` is unavoidable, use `$wpdb->prepare()` (§7.6).
6. **No queries for data the current page does not render.** No unbounded queries. No writes on GET requests (§8.1, §8.3).
7. **Enqueue conditionally from the owning class.** No script or style is loaded site-wide unless every page needs it (§8.4).
8. **Images go through `wp_get_attachment_image()`** or `the_post_thumbnail()` with a registered size (§8.5).
9. **Nothing fatals when ACF or Composer's `vendor/` is missing** (§4, §5.4).
10. **Prefix every global symbol** (functions, constants, handles, options, hooks, cache keys, REST namespace) with the theme prefix.

---

## 3. Folder structure

Create exactly this layout. Omit a folder only when the theme has nothing to put in it.

```
acme/
├── style.css                    # Theme header (§3.3). No build output here.
├── functions.php                # Bootstrap only (§4).
├── index.php                    # Required fallback template.
├── header.php                   # <head>, wp_head(), body open, site nav partial. No page data queries.
├── footer.php                   # Footer chrome, wp_footer().
├── front-page.php               # Thin: get_header() → get_template_part() → get_footer().
├── page.php  single.php  archive.php  search.php  404.php  sidebar.php  comments.php
├── page-{name}.php              # Page templates with a "Template Name:" header. Thin.
├── archive-{post-type}.php      # CPT archive templates. Thin.
├── _partials/                   # Fragments shared by several templates
│   ├── _site-nav.php            #   One navigation partial (never duplicate nav markup)
│   └── _hero.php                #   Receives data via $args only
├── template-parts/
│   ├── content-{name}.php       # Body of page-{name}.php / front-page.php
│   ├── content-none.php
│   └── single/
│       ├── content.php          # Default single body (automatic fallback)
│       └── content-{post-type}.php
├── app/                         # PSR-4 root → namespace Acme\
│   ├── Core/
│   │   ├── Core.php             # Theme setup: supports, menus, sidebars, image sizes, ACF JSON paths
│   │   ├── Assets.php           # Site-wide styles/scripts, fonts, preloads
│   │   ├── AdminCustomizer.php  # Customizer panels, sections, settings, controls
│   │   └── MenuWalker.php       # Custom Walker_Nav_Menu (if needed)
│   ├── Pages/
│   │   ├── Init.php             # Registry: boots every page class
│   │   └── {PageName}.php       # One class per page template
│   ├── PostTypes/
│   │   ├── Init.php
│   │   └── {PostType}.php       # One class per post type
│   ├── Classes/
│   │   ├── Init.php
│   │   └── {Feature}.php        # Cross-cutting features tied to no single page or type
│   ├── Traits/
│   │   └── Singleton.php
│   └── Helpers/
│       └── helpers.php          # Small prefixed functions used by templates
├── inc/
│   ├── define-paths.php         # Path, URL and namespace constants
│   ├── template-tags.php        # Prefixed template-tag functions (acme_posted_on(), …)
│   └── template-functions.php   # Small procedural filters (body_class, pingback). No bootstrapping.
├── acf-json/                    # ACF Local JSON. Only if ACF is used.
├── assets/
│   ├── dist/output.css          # Compiled CSS (committed build output)
│   ├── scripts/main.js          # Site-wide behaviour
│   ├── scripts/{name}.js        # One file per page or feature
│   ├── images/
│   ├── fonts/                   # Self-hosted .woff2
│   └── vendor/{lib}-{version}/  # Pinned third-party front-end libraries
├── src/input.css                # CSS source (e.g. Tailwind entry)
├── languages/
├── composer.json                # "Acme\\": "app/", files: ["app/Helpers/helpers.php"]
├── package.json  tailwind.config.js  phpcs.xml.dist
└── vendor/                      # composer install --no-dev --optimize-autoloader
```

Do not create `inc/customizer.php`, a top-level `js/` folder, or a `components/` folder. Customizer code belongs in `Core\AdminCustomizer`, and all JavaScript goes in `assets/scripts/`.

### 3.1 What goes where

| You are adding… | Put it in | Not in |
|---|---|---|
| Theme supports, menus, sidebars, image sizes | `Core\Core::setup()` | `functions.php` |
| A stylesheet or script every page needs | `Core\Assets` | a page class |
| A script or style for one page | that page's class in `app/Pages/` | `Core\Assets` |
| Data a page template renders | public getter on its `Pages\{Page}` class | the template file, `header.php` |
| Post type registration, admin labels, title placeholder | `PostTypes\{Type}` | a page class |
| Queries for one post type that several pages reuse | `PostTypes\{Type}` | duplicated per page |
| A REST route or AJAX handler | the class that owns the data | `functions.php` |
| A Customizer setting | `Core\AdminCustomizer` | templates |
| Feature spanning many pages (search, view counter) | `Classes\{Feature}` | `helpers.php` |
| A small formatting helper used in templates | `app/Helpers/helpers.php` (prefixed) | a class |
| Markup shared by more than one template | `_partials/_{name}.php` | copy-paste |

### 3.2 Naming

- **Classes:** StudlyCaps. The file name equals the class name (`Events.php` → `Acme\Pages\Events`). Namespace equals folder.
- **Methods:** `snake_case`, verb first (`get_events()`, `enqueue_assets()`, `register_routes()`). Don't mix in camelCase.
- **Templates:** `page-{name}.php`, `archive-{post-type}.php`, `template-parts/content-{name}.php`, `template-parts/single/content-{post-type}.php`, `_partials/_{name}.php`.
- **Page template names:** `{name}` must not equal any page's slug. Otherwise the template hierarchy applies the file silently and `is_page_template()` returns false.
- **Script and style handles:** `acme-{name}` (`acme-events`).
- **Hooks you fire:** `acme_{noun}_{verb}` (`acme_event_data`).
- **Image sizes:** `acme-{purpose}` (`acme-card`, `acme-hero`).
- **REST namespace:** `acme/v1`.

### 3.3 `style.css` header

```css
/*!
Theme Name: Acme
Author: …
Description: …
Version: 1.0.0
Requires at least: 6.7
Tested up to: {current WordPress release}
Requires PHP: 7.4
License: GNU General Public License v2 or later
License URI: LICENSE
Text Domain: acme
*/
```

Keep `Requires PHP` and `Requires at least` accurate for the code you write. The code in this file needs PHP 7.4 and WordPress 6.7, because script-module data needs 6.7. Bump `Version` on every release.

---

## 4. Bootstrap: `functions.php`

`functions.php` holds only constants, the autoloader, includes, and the Init calls. It never registers hooks with inline closures, enqueues assets, or contains business logic.

```php
<?php
/**
 * Theme bootstrap. Keep this file thin.
 *
 * @package Acme
 */

defined( 'ABSPATH' ) || exit;

define( 'ACME_VERSION', '1.0.0' );
define( 'ACME_DIR', get_template_directory() );
define( 'ACME_URI', get_template_directory_uri() );

// Composer autoloader when present; otherwise a minimal PSR-4 fallback so a
// missing vendor/ folder never takes the site down.
if ( is_readable( ACME_DIR . '/vendor/autoload.php' ) ) {
	require ACME_DIR . '/vendor/autoload.php';
} else {
	spl_autoload_register(
		static function ( $class ) {
			$prefix = 'Acme\\';
			if ( 0 !== strpos( $class, $prefix ) ) {
				return;
			}
			$file = ACME_DIR . '/app/' . str_replace( '\\', '/', substr( $class, strlen( $prefix ) ) ) . '.php';
			if ( is_readable( $file ) ) {
				require $file;
			}
		}
	);
	require ACME_DIR . '/app/Helpers/helpers.php';
}

require ACME_DIR . '/inc/define-paths.php';
require ACME_DIR . '/inc/template-tags.php';
require ACME_DIR . '/inc/template-functions.php';

Acme\Core\Core::get_instance();
Acme\PostTypes\Init::init();
Acme\Pages\Init::init();
Acme\Classes\Init::init();
```

`inc/define-paths.php` defines constants only, and never calls URL builders that depend on request state:

```php
<?php
defined( 'ABSPATH' ) || exit;

define( 'ACME_ASSETS_URI', ACME_URI . '/assets' );
define( 'ACME_ASSETS_DIR', ACME_DIR . '/assets' );
define( 'ACME_PARTIALS', '_partials' );          // used with get_template_part()
define( 'ACME_REST_NAMESPACE', 'acme/v1' );      // build URLs with rest_url( ACME_REST_NAMESPACE . '/…' )
```

**MUST:**

- Use `get_template_directory()` and `get_template_directory_uri()` for the theme's own files. Use the `get_stylesheet_*` functions only when a child theme is meant to override that file.
- Do not call translation functions (`__()`, `esc_html__()`, …) at file load or in constructors. Call them only inside callbacks on `after_setup_theme` or later. Since WordPress 6.7, translations requested earlier trigger a "translation loading triggered too early" notice.
- Deploy `vendor/` built with `composer install --no-dev --optimize-autoloader`, or rely on the fallback autoloader. Never deploy dev dependencies.

---

## 5. Class pattern

### 5.1 Singleton trait: `app/Traits/Singleton.php`

Use one trait. Do not copy `get_instance()` into every class.

```php
<?php
namespace Acme\Traits;

defined( 'ABSPATH' ) || exit;

trait Singleton {

	/** @var static|null One instance per using class. */
	private static $instance = null;

	final public static function get_instance() {
		if ( null === self::$instance ) {
			self::$instance = new self();
		}
		return self::$instance;
	}

	/** Protected: forces get_instance(), so hooks are never registered twice. */
	protected function __construct() {
		$this->hooks();
	}

	/** Register actions and filters. Override in the using class. */
	protected function hooks() {}

	private function __clone() {}

	public function __wakeup() {
		throw new \LogicException( 'Cannot unserialize a singleton.' );
	}
}
```

### 5.2 Init registries: `app/{Folder}/Init.php`

```php
<?php
namespace Acme\Pages;

defined( 'ABSPATH' ) || exit;

final class Init {

	/** One line per page class. Order does not matter; constructors only add hooks. */
	private const CLASSES = array(
		Homepage::class,
		Events::class,
	);

	public static function init() {
		foreach ( self::CLASSES as $class ) {
			$class::get_instance();
		}
	}
}
```

Use the same shape for `PostTypes\Init` and `Classes\Init`. Remove commented-out entries instead of leaving them.

### 5.3 Rules for every class in `app/`

1. The first line after the namespace and `use` statements is `defined( 'ABSPATH' ) || exit;`.
2. Declare classes `final` unless you designed them for extension.
3. `hooks()` only calls `add_action()` and `add_filter()`. Constructors never query, echo, or read request data.
4. Put the condition in the callback, not around the registration. For example, `enqueue_assets()` returns early when the page doesn't match.
5. Use class constants for post type slugs, template file names, handles, meta keys and limits (`POST_TYPE`, `TEMPLATE`, `MAX_PER_PAGE`). Never repeat a string literal across methods.
6. Data getters return raw arrays and scalars and never echo. Escaping happens in templates. A method that must return HTML is named `get_*_html()` and returns markup that is already escaped or passed through `wp_kses_post()`.
7. Build each item's array in one private formatter, such as `format_event( WP_Post $post )`, and reuse it. Don't copy the item array into several methods.
8. Add parameter and return types where WordPress always passes that type. Leave hook callback parameters untyped when core can pass `null` or mixed values.
9. Templates get instances only through `::get_instance()`. Never use `new` on a singleton.
10. Delete dead and commented-out code. Don't ship it.

### 5.4 Helpers: `app/Helpers/helpers.php`

Keep helpers small, pure, and prefixed. Make the `function_exists()` guard name match the function name exactly.

```php
<?php
defined( 'ABSPATH' ) || exit;

/**
 * ACF-safe field read. Returns $default when ACF is inactive or the field is empty (null).
 * Pass $format = false for the raw stored value (e.g. date pickers: 'Y-m-d H:i:s').
 */
function acme_field( $selector, $post_id = false, $default = null, $format = true ) {
	if ( ! function_exists( 'get_field' ) ) {
		return $default;
	}
	$value = get_field( $selector, $post_id, $format );
	return null === $value ? $default : $value;
}

/** Cache-busting version: file mtime for built assets, theme version as fallback. */
function acme_asset_version( $relative_path ) {
	$file = ACME_DIR . '/' . ltrim( $relative_path, '/' );
	return is_readable( $file ) ? (string) filemtime( $file ) : ACME_VERSION;
}

/** Theme asset URL. */
function acme_asset_url( $relative_path ) {
	return ACME_URI . '/' . ltrim( $relative_path, '/' );
}

/**
 * Read-only scalar from the query string, unslashed and sanitized. Rejects arrays.
 * Use only for display and filtering, never to authorize a state change.
 */
function acme_query_param( $key, $sanitizer = 'sanitize_text_field', $default = '' ) {
	// phpcs:ignore WordPress.Security.NonceVerification.Recommended -- read-only public filter.
	if ( ! isset( $_GET[ $key ] ) || ! is_scalar( $_GET[ $key ] ) ) {
		return $default;
	}
	// phpcs:ignore WordPress.Security.NonceVerification.Recommended, WordPress.Security.ValidatedSanitizedInput.InputNotSanitized -- sanitized via $sanitizer.
	return call_user_func( $sanitizer, wp_unslash( $_GET[ $key ] ) );
}

/** Multibyte-safe truncation for plain text. */
function acme_truncate( $text, $length = 100, $more = '…' ) {
	$text = wp_strip_all_tags( (string) $text );
	return mb_strlen( $text ) > $length ? rtrim( mb_substr( $text, 0, $length ) ) . $more : $text;
}
```

Every ACF read in the theme goes through `acme_field()` or an equivalent guarded call, so deactivating ACF hides sections instead of causing a fatal error.

### 5.5 Core setup: `app/Core/Core.php`

```php
<?php
namespace Acme\Core;

use Acme\Traits\Singleton;

defined( 'ABSPATH' ) || exit;

final class Core {
	use Singleton;

	protected function hooks() {
		add_action( 'after_setup_theme', array( $this, 'setup' ) );
		add_action( 'after_setup_theme', array( $this, 'content_width' ), 0 );
		add_action( 'widgets_init', array( $this, 'register_sidebars' ) );
		add_action( 'after_switch_theme', static function () { flush_rewrite_rules(); } ); // Only place rules are flushed.

		add_filter( 'acf/settings/save_json', array( $this, 'acf_json_save_path' ) );
		add_filter( 'acf/settings/load_json', array( $this, 'acf_json_load_paths' ) );
		add_filter( 'acf/settings/show_admin', array( $this, 'acf_show_admin' ) );

		Assets::get_instance();
		AdminCustomizer::get_instance();
	}

	public function setup() {
		load_theme_textdomain( 'acme', ACME_DIR . '/languages' );

		add_theme_support( 'title-tag' );
		add_theme_support( 'automatic-feed-links' );
		add_theme_support( 'post-thumbnails' );
		add_theme_support( 'custom-logo', array( 'height' => 250, 'width' => 250, 'flex-width' => true, 'flex-height' => true ) );
		add_theme_support( 'html5', array( 'search-form', 'comment-form', 'comment-list', 'gallery', 'caption', 'style', 'script', 'navigation-widgets' ) );
		add_theme_support( 'customize-selective-refresh-widgets' );

		// Register every size the design displays. Never output 'full' in cards or lists.
		add_image_size( 'acme-card', 600, 400, true );
		add_image_size( 'acme-hero', 1920, 1080, true );

		register_nav_menus(
			array(
				'primary'     => __( 'Primary', 'acme' ),
				'quick-links' => __( 'Quick Links', 'acme' ),
			)
		);
	}

	public function content_width() {
		$GLOBALS['content_width'] = (int) apply_filters( 'acme_content_width', 640 );
	}

	public function register_sidebars() {
		register_sidebar(
			array(
				'name'          => __( 'Sidebar', 'acme' ),
				'id'            => 'sidebar-1',
				'before_widget' => '<section id="%1$s" class="widget %2$s">',
				'after_widget'  => '</section>',
				'before_title'  => '<h2 class="widget-title">',
				'after_title'   => '</h2>',
			)
		);
	}

	public function acf_json_save_path() {
		return ACME_DIR . '/acf-json';
	}

	public function acf_json_load_paths( $paths ) {
		unset( $paths[0] );
		$paths[] = ACME_DIR . '/acf-json';
		return $paths;
	}

	/** Field-group editing UI only outside production. */
	public function acf_show_admin() {
		return in_array( wp_get_environment_type(), array( 'local', 'development', 'staging' ), true );
	}
}
```

### 5.6 Page class: `app/Pages/{PageName}.php`

A page class owns its template's data getters, its conditional assets, and its endpoints. The following is the reference implementation. Copy its shape.

```php
<?php
namespace Acme\Pages;

use Acme\PostTypes\Event;
use Acme\Traits\Singleton;
use WP_Post;
use WP_Query;
use WP_REST_Request;
use WP_REST_Server;

defined( 'ABSPATH' ) || exit;

final class Events {
	use Singleton;

	public const POST_TYPE     = Event::POST_TYPE; // Reference the owner's constant; never retype the slug.
	public const TEMPLATE      = 'page-event.php';
	private const HANDLE       = 'acme-events';
	private const MAX_PER_PAGE = 24;
	private const YEARS_CACHE  = 'acme_event_years';

	/** Public filter param => taxonomy. Only these are ever queried. */
	private const FILTERS = array(
		'industry' => 'industry',
		'location' => 'location',
		'year'     => 'event_year',
	);

	protected function hooks() {
		add_action( 'wp_enqueue_scripts', array( $this, 'enqueue_assets' ) );
		add_action( 'rest_api_init', array( $this, 'register_routes' ) );
		add_action( 'save_post_' . self::POST_TYPE, array( $this, 'flush_cache' ) ); // Also fires on trash/untrash.
	}

	/* ---------- Assets ---------- */

	public function enqueue_assets() {
		if ( ! is_page_template( self::TEMPLATE ) ) {
			return;
		}
		wp_enqueue_script(
			self::HANDLE,
			acme_asset_url( 'assets/scripts/events.js' ),
			array(),
			acme_asset_version( 'assets/scripts/events.js' ),
			array( 'strategy' => 'defer', 'in_footer' => true )
		);
		wp_add_inline_script(
			self::HANDLE,
			'window.acmeEvents = ' . wp_json_encode( array( 'endpoint' => rest_url( ACME_REST_NAMESPACE . '/events' ) ) ) . ';',
			'before'
		);
	}

	/* ---------- REST ---------- */

	public function register_routes() {
		$slug = array(
			'type'              => 'string',
			'default'           => '',
			'sanitize_callback' => 'sanitize_title',
			'validate_callback' => 'rest_validate_request_arg',
		);

		register_rest_route(
			ACME_REST_NAMESPACE,
			'/events',
			array(
				'methods'             => WP_REST_Server::READABLE,
				'callback'            => array( $this, 'rest_get_events' ),
				'permission_callback' => '__return_true', // Public, read-only, published content only.
				'args'                => array(
					'status'   => array( 'type' => 'string', 'enum' => array( 'upcoming', 'past' ), 'default' => 'upcoming' ),
					'industry' => $slug,
					'location' => $slug,
					'year'     => $slug,
					'page'     => array( 'type' => 'integer', 'default' => 1, 'minimum' => 1, 'maximum' => 1000 ),
					'per_page' => array( 'type' => 'integer', 'default' => 9, 'minimum' => 1, 'maximum' => self::MAX_PER_PAGE ),
				),
			)
		);
	}

	public function rest_get_events( WP_REST_Request $request ) {
		return rest_ensure_response(
			$this->get_events( $request->get_params() )
		);
	}

	/* ---------- Data ---------- */

	/**
	 * @param array $filters status, industry, location, year, page, per_page. Untrusted: re-validated here.
	 * @return array{items: array, page: int, total_pages: int, total: int}
	 */
	public function get_events( array $filters = array() ) {
		$filters  = wp_parse_args( $filters, array( 'status' => 'upcoming', 'page' => 1, 'per_page' => 9 ) );
		$upcoming = 'past' !== $filters['status'];
		$page     = max( 1, (int) $filters['page'] );
		$per_page = min( max( 1, (int) $filters['per_page'] ), self::MAX_PER_PAGE );

		$args = array(
			'post_type'           => self::POST_TYPE,
			'post_status'         => 'publish',
			'posts_per_page'      => $per_page,
			'paged'               => $page,
			'ignore_sticky_posts' => true,
			'meta_key'            => 'event_datetime', // phpcs:ignore WordPress.DB.SlowDBQuery -- single indexed key, bounded page.
			'orderby'             => 'meta_value',
			'order'               => $upcoming ? 'ASC' : 'DESC',
			'meta_query'          => array( // phpcs:ignore WordPress.DB.SlowDBQuery
				array(
					'key'     => 'event_datetime',
					'value'   => wp_date( 'Y-m-d H:00:00' ), // Hour granularity keeps core's query cache effective.
					'compare' => $upcoming ? '>=' : '<',
					'type'    => 'DATETIME',
				),
			),
		);

		$tax_query = array();
		foreach ( self::FILTERS as $param => $taxonomy ) {
			$slug = isset( $filters[ $param ] ) ? sanitize_title( (string) $filters[ $param ] ) : '';
			if ( '' !== $slug ) {
				$tax_query[] = array( 'taxonomy' => $taxonomy, 'field' => 'slug', 'terms' => $slug );
			}
		}
		if ( $tax_query ) {
			$args['tax_query'] = array_merge( array( 'relation' => 'AND' ), $tax_query ); // phpcs:ignore WordPress.DB.SlowDBQuery
		}

		$query = new WP_Query( $args );

		return array(
			'items'       => array_map( array( $this, 'format_event' ), $query->posts ),
			'page'        => $page,
			'total_pages' => (int) $query->max_num_pages,
			'total'       => (int) $query->found_posts,
		);
	}

	/** Terms for a filter dropdown. Core caches term queries; no extra cache needed. */
	public function get_filter_terms( $param ) {
		if ( ! isset( self::FILTERS[ $param ] ) ) {
			return array();
		}
		$terms = get_terms( array( 'taxonomy' => self::FILTERS[ $param ], 'hide_empty' => true ) );
		if ( is_wp_error( $terms ) ) {
			return array();
		}
		return array_map(
			static function ( $term ) {
				return array( 'name' => $term->name, 'slug' => $term->slug );
			},
			$terms
		);
	}

	/** Raw SQL example: prepared, cached under a fixed key, invalidated on save. */
	public function get_event_years() {
		$years = get_transient( self::YEARS_CACHE );
		if ( false !== $years ) {
			return $years;
		}
		global $wpdb;
		$years = $wpdb->get_col( // phpcs:ignore WordPress.DB.DirectDatabaseQuery -- cached below.
			$wpdb->prepare(
				"SELECT DISTINCT YEAR(post_date) FROM {$wpdb->posts} WHERE post_type = %s AND post_status = %s ORDER BY 1 DESC",
				self::POST_TYPE,
				'publish'
			)
		);
		$years = array_map( 'intval', $years ?: array() );
		set_transient( self::YEARS_CACHE, $years, DAY_IN_SECONDS );
		return $years;
	}

	public function flush_cache( $post_id ) {
		if ( self::POST_TYPE === get_post_type( $post_id ) ) {
			delete_transient( self::YEARS_CACHE );
		}
	}

	/** One shape for templates and REST alike. Plain text and IDs; escaping happens at output. */
	private function format_event( WP_Post $post ) {
		$industries = get_the_terms( $post, 'industry' ); // Uses the term cache WP_Query primed.

		return array(
			'id'         => $post->ID,
			'title'      => html_entity_decode( wp_strip_all_tags( get_the_title( $post ) ), ENT_QUOTES, 'UTF-8' ),
			'url'        => get_permalink( $post ),
			'datetime'   => (string) acme_field( 'event_datetime', $post->ID, '', false ), // Raw 'Y-m-d H:i:s'.
			'location'   => (string) acme_field( 'event_location', $post->ID, '' ),
			'image_id'   => (int) get_post_thumbnail_id( $post ),
			'image_html' => get_the_post_thumbnail( $post, 'acme-card' ), // Core-built, escaped markup.
			'industries' => ( $industries && ! is_wp_error( $industries ) ) ? wp_list_pluck( $industries, 'name' ) : array(),
		);
	}
}
```

### 5.7 Post type class: `app/PostTypes/{PostType}.php`

If the project registers post types and taxonomies through ACF Local JSON (`acf-json/post_type_*.json`, `taxonomy_*.json`), keep doing that, and use the class only for behaviour. Otherwise register in code. Never register the same post type both ways.

```php
<?php
namespace Acme\PostTypes;

use Acme\Traits\Singleton;

defined( 'ABSPATH' ) || exit;

final class Event {
	use Singleton;

	public const POST_TYPE = 'event';

	protected function hooks() {
		add_action( 'init', array( $this, 'register' ) );
		add_filter( 'enter_title_here', array( $this, 'title_placeholder' ), 10, 2 );
	}

	public function register() {
		register_post_type(
			self::POST_TYPE,
			array(
				'labels'       => array(
					'name'          => __( 'Events', 'acme' ),
					'singular_name' => __( 'Event', 'acme' ),
					'add_new_item'  => __( 'Add New Event', 'acme' ),
					'edit_item'     => __( 'Edit Event', 'acme' ),
					'all_items'     => __( 'All Events', 'acme' ),
				),
				'public'       => true,
				'has_archive'  => 'events',
				'rewrite'      => array( 'slug' => 'events', 'with_front' => false ),
				'supports'     => array( 'title', 'editor', 'thumbnail', 'excerpt' ),
				'show_in_rest' => true,
				'menu_icon'    => 'dashicons-calendar-alt',
			)
		);
	}

	public function title_placeholder( $title, $post ) {
		return ( $post && self::POST_TYPE === $post->post_type ) ? __( 'Event name', 'acme' ) : $title;
	}
}
```

When you relabel a core type (for example, renaming "Posts" to "News"), use the `post_type_labels_post` filter and wrap every label in `__()`. Do not mutate the `$wp_post_types` or `$menu` globals.

---

## 6. Templates

### 6.1 Page templates are thin

```php
<?php
/**
 * Template Name: Event Page
 *
 * @package Acme
 */

get_header();
get_template_part( 'template-parts/content', 'event' );
get_footer();
```

### 6.2 Template parts fetch through classes, read input safely, and escape everything

```php
<?php
/**
 * Events listing body.
 *
 * @package Acme
 */

use Acme\Pages\Events;

defined( 'ABSPATH' ) || exit;

$acme_events = Events::get_instance();
$acme_result = $acme_events->get_events(
	array(
		'status'   => acme_query_param( 'status', 'sanitize_key', 'upcoming' ),
		'industry' => acme_query_param( 'industry', 'sanitize_title' ),
		'page'     => max( 1, absint( get_query_var( 'paged' ) ) ),
	)
);
?>
<section class="events" aria-labelledby="events-title">
	<h2 id="events-title"><?php esc_html_e( 'Events', 'acme' ); ?></h2>

	<?php if ( empty( $acme_result['items'] ) ) : ?>
		<p><?php esc_html_e( 'No events found.', 'acme' ); ?></p>
	<?php else : ?>
		<ul class="events__list">
			<?php foreach ( $acme_result['items'] as $acme_event ) : ?>
				<li class="events__item">
					<a href="<?php echo esc_url( $acme_event['url'] ); ?>">
						<?php echo wp_get_attachment_image( $acme_event['image_id'], 'acme-card' ); // Core-escaped. ?>
						<h3><?php echo esc_html( $acme_event['title'] ); ?></h3>
						<?php if ( $acme_event['datetime'] ) : ?>
							<time datetime="<?php echo esc_attr( mysql2date( 'c', $acme_event['datetime'] ) ); ?>">
								<?php echo esc_html( mysql2date( get_option( 'date_format' ), $acme_event['datetime'] ) ); ?>
							</time>
						<?php endif; ?>
					</a>
				</li>
			<?php endforeach; ?>
		</ul>
		<?php
		echo wp_kses_post(
			(string) paginate_links(
				array(
					'total'   => $acme_result['total_pages'],
					'current' => $acme_result['page'],
				)
			)
		);
		?>
	<?php endif; ?>
</section>
```

Prefix template-scope variables (`$acme_…`). Templates run in the global scope.

### 6.3 Partials receive data only through `$args`

Call site:

```php
$acme_page_id = get_queried_object_id();

get_template_part(
	ACME_PARTIALS . '/_hero',
	null,
	array(
		'title'       => acme_field( 'page_hero_title', $acme_page_id, '' ),
		'subtitle'    => acme_field( 'hero_subtitle', $acme_page_id, '' ),
		'image_id'    => (int) acme_field( 'page_hero_background_image', $acme_page_id, 0 ), // ACF return format: ID.
		'button_text' => acme_field( 'page_button_title', $acme_page_id, '' ),
		'button_url'  => acme_field( 'page_button_url', $acme_page_id, '' ),
	)
);
```

`_partials/_hero.php`:

```php
<?php
defined( 'ABSPATH' ) || exit;

$args = wp_parse_args(
	$args,
	array( 'title' => '', 'subtitle' => '', 'image_id' => 0, 'button_text' => '', 'button_url' => '' )
);
?>
<div class="hero">
	<?php
	if ( $args['image_id'] ) {
		// LCP image: real <img>, eager, high priority, responsive. Never a CSS background for the hero.
		echo wp_get_attachment_image(
			$args['image_id'],
			'acme-hero',
			false,
			array( 'class' => 'hero__bg', 'loading' => false, 'fetchpriority' => 'high', 'sizes' => '100vw', 'alt' => '' )
		);
	}
	?>
	<div class="hero__body">
		<?php if ( $args['title'] ) : ?>
			<h1><?php echo esc_html( acme_truncate( $args['title'], 100 ) ); ?></h1>
		<?php endif; ?>
		<?php if ( $args['subtitle'] ) : ?>
			<p><?php echo esc_html( acme_truncate( $args['subtitle'], 200 ) ); ?></p>
		<?php endif; ?>
		<?php if ( $args['button_text'] && $args['button_url'] ) : ?>
			<a class="hero__cta" href="<?php echo esc_url( $args['button_url'] ); ?>"><?php echo esc_html( $args['button_text'] ); ?></a>
		<?php endif; ?>
	</div>
</div>
```

**MUST:**

- Never use `include`, `include_once`, or `require` for templates or partials, and never rely on variables leaking in from the caller. `include_once` also renders nothing the second time it runs.
- Keep exactly one navigation markup partial (`_partials/_site-nav.php`). `header.php` chooses a modifier class, not a different copy of the nav.
- `header.php` and `footer.php` contain no queries for page content (carousels, heroes, listings). That data is fetched by the template part that renders it.
- Every template, including bare ones such as a login page, calls `wp_head()`, `wp_body_open()` and `wp_footer()`. Load styles by enqueueing them, never with hard-coded `<link>` or `@import` tags.
- `single.php` dispatches with `get_template_part( 'template-parts/single/content', get_post_type() )`, and `template-parts/single/content.php` is the fallback.
- Use conditionals with their real signatures: `is_post_type_archive( 'event' )`, not `is_archive( 'event' )`; `is_singular( array( 'event', 'job' ) )`; and `is_page_template( 'page-event.php' )` in place of slug checks such as `is_page( 'events' )`.

---

## 7. Security

### 7.1 Output escaping (late, context-specific)

| Context | Use | Notes |
|---|---|---|
| Text between tags | `esc_html()` | |
| Translatable literal | `esc_html_e( 'Literal', 'acme' )`, `esc_html__()` | The first argument must be a string literal. |
| Translatable literal with a value | `printf( esc_html__( '%s days left', 'acme' ), esc_html( number_format_i18n( $n ) ) )` | Use `_n()` for plurals. |
| HTML attribute | `esc_attr()` | Includes `alt`, `placeholder`, `data-*`, and `value`. |
| `class` attribute built from data | `esc_attr()` on a list built with `sanitize_html_class()` | |
| `href`, `src`, `action` | `esc_url()` | Also wrap any `add_query_arg()` output. |
| URL inside an inline style | `style="background-image:url('<?php echo esc_url( $url ); ?>')"` | Quote it. Prefer `<img>`. |
| Rich text (WYSIWYG, ACF wysiwyg) | `wp_kses_post()` | Or `apply_filters( 'the_content', … )` for post content. |
| Limited markup | `wp_kses( $html, array( 'a' => array( 'href' => true ), 'strong' => array() ) )` | |
| Textarea contents | `esc_textarea()` | |
| Data passed to JavaScript | `wp_json_encode()` inside `wp_add_inline_script()` or script-module data (§8.4) | Never `json_encode` echoed into a `<script>`. |
| Core functions returning safe markup | `wp_get_attachment_image()`, `get_the_post_thumbnail()`, `paginate_links()` (wrap in `wp_kses_post`), `wp_nav_menu()` | |

**MUST NOT:**

- `__( $variable )` or `esc_html__( $variable )`. Translation functions only take literals, and dynamic text is escaped with `esc_html()`.
- `<?php esc_attr( $x ); ?>` without `echo`. This silently prints nothing.
- `esc_url( $url, 'acme' )`. The second parameter is an allowlist of protocols, not a text domain.
- Echoing ACF or `get_theme_mod()` values unescaped. `get_field()` returns unescaped values.
- `ucfirst( $_GET['x'] )` or any request value echoed without sanitizing and escaping.

Custom walkers (`Core\MenuWalker`) run every attribute through `esc_attr()`, `href` through `esc_url()`, and the title through `apply_filters( 'the_title', … )` exactly as `Walker_Nav_Menu` does. Build attributes from an array and escape each one.

### 7.2 Input: unslash, sanitize, validate

| Input | Sanitize / validate with |
|---|---|
| ID, page number | `absint()`, then clamp: `max( 1, … )` |
| Count or limit | `min( max( 1, (int) $v ), self::MAX_PER_PAGE )`. Never allow `-1` from a request. |
| Key, enum, status | `sanitize_key()`, then `in_array( $v, self::ALLOWED, true )` |
| Slug or term | `sanitize_title()` |
| Single-line text, search | `sanitize_text_field()` |
| Multi-line text | `sanitize_textarea_field()` |
| Email | `sanitize_email()` + `is_email()` |
| URL to store | `esc_url_raw()` (or `sanitize_url()`) |
| Hex colour | `sanitize_hex_color()` |
| Rich HTML to store | `wp_kses_post()` |
| Array input | `array_map( 'absint', (array) $v )`. Reject unexpected arrays (`is_scalar()`). |

**MUST:**

- Call `wp_unslash()` before sanitizing any `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE` or `$_SERVER` value.
- Never pass raw request data into `WP_Query`, `get_posts`, `get_terms`, SQL, `include`, redirects, or markup.
- Read public query-string filters through `acme_query_param()` or a REST `args` schema.
- Validate any `orderby` or `order` value against an allowlist.

### 7.3 Nonces and capabilities

| Request type | Required |
|---|---|
| Public, read-only (listings, filters, load-more) | REST GET + `args` schema + `'permission_callback' => '__return_true'`. **No nonce.** Full-page caches serve nonces longer than their 12–24 h lifetime, so a nonce-gated public read breaks on cached pages and adds no protection for anonymous users. |
| Public write (contact form, view beacon) | POST only. Strict validation, idempotent or rate-limited (cookie or transient per IP hash), and no privilege escalation possible. |
| Logged-in write | POST + nonce (`check_ajax_referer()` / `check_admin_referer()` / REST `X-WP-Nonce` with action `wp_rest`) **and** `current_user_can( '{specific capability}' )` |
| Admin settings or form | `wp_nonce_field( 'acme_save_x', 'acme_nonce' )` + `check_admin_referer( 'acme_save_x', 'acme_nonce' )` + `current_user_can( 'manage_options' )` (or a narrower capability) |
| Per-object action | `current_user_can( 'edit_post', $post_id )`, a meta capability with the object ID |

Never perform a state change on GET. That includes logout or view-count links, because WordPress 6.8+ speculative loading may prefetch or prerender same-site links. To exclude a theme path from speculation, use the `wp_speculation_rules_href_exclude_paths` filter.

### 7.4 REST endpoints (preferred for new endpoints)

- Register on `rest_api_init` in the owning class, under the `ACME_REST_NAMESPACE` namespace.
- `permission_callback` is always present. Use `'__return_true'` only for public reads of published data. Otherwise use a closure that returns `current_user_can( … )`.
- Every arg declares a `type`. Use `enum`, `minimum`, `maximum`, and `default` as needed. With only schema keys, core validates and sanitizes the arg. If you add a custom `sanitize_callback`, also set `'validate_callback' => 'rest_validate_request_arg'`.
- Return `rest_ensure_response( $data )`, or `new WP_Error( 'acme_not_found', __( 'Not found.', 'acme' ), array( 'status' => 404 ) )`.
- Query only `post_status => 'publish'` in public endpoints, unless the caller has passed a capability check.
- Build endpoint URLs with `rest_url()`. Never hard-code `/wp-json/`, which breaks with plain permalinks and subdirectory installs.
- **Client side:** read the endpoint from localized data. For logged-in writes, send `X-WP-Nonce` with `credentials: 'same-origin'`. Render with `textContent` and `createElement`. Inject `innerHTML` or `insertAdjacentHTML` only for server-built, already-escaped markup (such as `image_html`).

### 7.5 admin-ajax and admin-post handlers

Keep existing `wp_ajax_*` handlers working, but harden them. Use REST for new endpoints.

```php
// In hooks():
add_action( 'wp_ajax_acme_save_preference', array( $this, 'ajax_save_preference' ) ); // No nopriv: logged-in only.

public function ajax_save_preference() {
	check_ajax_referer( 'acme_save_preference', 'nonce' ); // Dies with 403 on failure.
	if ( ! current_user_can( 'read' ) ) {
		wp_send_json_error( array( 'message' => __( 'Not allowed.', 'acme' ) ), 403 );
	}
	$choice = isset( $_POST['choice'] ) ? sanitize_key( wp_unslash( $_POST['choice'] ) ) : '';
	if ( ! in_array( $choice, array( 'grid', 'list' ), true ) ) {
		wp_send_json_error( array( 'message' => __( 'Invalid choice.', 'acme' ) ), 400 );
	}
	update_user_meta( get_current_user_id(), 'acme_view', $choice );
	wp_send_json_success();
}
```

For form posts, register `admin_post_acme_{action}`. Verify with `check_admin_referer()` and `current_user_can()`, then finish with `wp_safe_redirect( wp_get_referer() ?: admin_url() ); exit;`.

Register `wp_ajax_nopriv_*` only for public reads, and those should be REST GET routes anyway (§7.3).

### 7.6 Database

1. Prefer `WP_Query`, `get_posts()`, `get_terms()`, `get_post_meta()`, and `get_option()`. They are cached, filtered, and safe.
2. When raw SQL is unavoidable, use `$wpdb->prepare()` with `%d`, `%f`, `%s`, and `%i` for identifiers (WordPress 6.2+). Table names come from `$wpdb->posts` and similar properties, never from input.
3. Pass every `LIKE` fragment through `$wpdb->esc_like()` before preparing it: `'%' . $wpdb->esc_like( $term ) . '%'`.
4. Cache raw-query results (§8.2) and invalidate them on the hooks that change the underlying rows.
5. Never `unserialize()` request data or `extract()` arrays, and never `eval`.

### 7.7 Customizer and theme mods

Every `add_setting()` declares `type`, `capability`, `sanitize_callback`, and `default`.

```php
$wp_customize->add_section( 'acme_contact', array( 'title' => __( 'Contact', 'acme' ), 'panel' => 'acme' ) );

$wp_customize->add_setting(
	'acme_contact_email',
	array(
		'type'              => 'theme_mod',
		'capability'        => 'edit_theme_options',
		'default'           => '',
		'sanitize_callback' => 'sanitize_email',
	)
);
$wp_customize->add_control( 'acme_contact_email', array( 'label' => __( 'Contact email', 'acme' ), 'section' => 'acme_contact', 'type' => 'email' ) );

// Images: store the attachment ID, not a URL, so templates can use wp_get_attachment_image().
$wp_customize->add_setting( 'acme_secondary_logo', array( 'type' => 'theme_mod', 'capability' => 'edit_theme_options', 'default' => 0, 'sanitize_callback' => 'absint' ) );
$wp_customize->add_control( new \WP_Customize_Media_Control( $wp_customize, 'acme_secondary_logo', array( 'label' => __( 'Secondary logo', 'acme' ), 'section' => 'title_tagline', 'mime_type' => 'image' ) ) );
```

| Control type | `sanitize_callback` |
|---|---|
| text | `sanitize_text_field` |
| textarea | `sanitize_textarea_field` (or `wp_kses_post` if HTML is intended) |
| email | `sanitize_email` |
| url | `esc_url_raw` |
| number | `absint`, or a clamp closure |
| checkbox | `rest_sanitize_boolean` |
| select or radio | closure checking `in_array( $v, array_keys( $choices ), true )`, falling back to the default |
| colour | `sanitize_hex_color` |
| media or image | `absint` (attachment ID) |

Escape theme mods on output like any other data: `echo esc_html( get_theme_mod( 'acme_contact_email', '' ) );`. Enqueue Customizer preview scripts on `customize_preview_init` from paths that exist.

### 7.8 Third-party code, redirects, cookies, environment

- Front-end libraries live in `assets/vendor/{lib}-{version}/` and are enqueued locally with that version. Never load unpinned CDN URLs (such as `@next` or `@latest`): every change upstream is unreviewed code running on the site.
- Use `wp_safe_redirect()` followed by `exit;` for redirects. Use `wp_redirect()` only for vetted external hosts that you have allowed with the `allowed_redirect_hosts` filter.
- Set cookies before output, with `setcookie( $name, $value, array( 'expires' => time() + DAY_IN_SECONDS, 'path' => COOKIEPATH, 'domain' => COOKIE_DOMAIN, 'secure' => is_ssl(), 'httponly' => true, 'samesite' => 'Lax' ) )`.
- Branch on environment with `wp_get_environment_type()`, not custom constants.
- Never trust `get_current_screen()` to be non-null. Check it before reading properties.
- Keep site-level hardening already present in the theme, such as `add_filter( 'xmlrpc_enabled', '__return_false' )`. Don't add new site-policy features to the theme.

---

## 8. Performance

### 8.1 Queries

1. **Fetch only what the page renders.** No page-specific `get_field()`, `get_page_by_path()` or `WP_Query` calls in `header.php`, `footer.php`, or constructors. Use `get_option( 'page_on_front' )` and `get_option( 'page_for_posts' )` for those IDs instead of looking pages up by path.
2. **Bound every query.** Never use `posts_per_page => -1` on a set that can grow. Use a class constant cap and paginate.
3. **Tune the `WP_Query` args:**
   - set `'no_found_rows' => true` when you don't paginate;
   - set `'fields' => 'ids'` when you only need IDs;
   - set `'update_post_term_cache' => false` and `'update_post_meta_cache' => false` only when the loop reads no terms or meta, because `get_field()` relies on the primed meta cache;
   - set `'ignore_sticky_posts' => true` for secondary queries.
4. **Avoid slow patterns:**
   - `meta_query` with several `EXISTS` clauses, or `orderby => meta_value` on large sets. Model filterable attributes as taxonomies, and require fields at the editor level instead of `EXISTS`;
   - `'orderby' => 'rand'`;
   - large `post__not_in` arrays (fetch one extra and skip in PHP);
   - `'suppress_filters' => true` unless intended.
5. **Avoid N+1 queries in loops:**
   - use `get_the_terms()`, which reads the object-term cache that `WP_Query` primes. Never call `wp_get_post_terms()` or `wp_get_object_terms()` in a loop, because they bypass the cache and hit the database every time;
   - for ACF relationship and post-object fields, fetch the IDs and run one `WP_Query` with `'post__in' => $ids, 'orderby' => 'post__in'`, which primes the post, meta and term caches in one go.
6. **Use the main query.** For archives and listings that are the page's main content, adjust the main query in `pre_get_posts` (check `$query->is_main_query() && ! is_admin()`) instead of discarding it and running a second `WP_Query`.
7. **Use the right API with the right arguments:**
   - `get_term()` takes a term ID, never a post ID;
   - `get_the_content()` does not take a post ID (use `get_post_field( 'post_content', $id )`);
   - `get_the_title( $post )` is fine;
   - call `wp_reset_postdata()` after any loop that ran `the_post()`.

### 8.2 Caching

- Since WordPress 6.1, core caches `WP_Query` results, and since 6.0 term queries, whenever a persistent object cache exists, invalidating them automatically. **Do not wrap ordinary `WP_Query` or `get_terms()` calls in your own transients.**
- Cache only expensive work core doesn't cache, such as raw `$wpdb` aggregates, remote HTTP calls, and heavy computed arrays:
  - use **fixed keys** (`acme_event_years`) or a small finite set of keys;
  - store scalars, IDs, or plain arrays, never `WP_Post` objects;
  - set an expiration;
  - invalidate on the specific hooks that change the data (`save_post_{type}`, `deleted_post`, `edited_{taxonomy}`, `customize_save_after`).
- Use transients for cross-request caching. They use the object cache automatically when one exists. Use `wp_cache_get()` and `wp_cache_set()` with group `acme` for per-request memoization.
- Never put a timestamp, user input, or a hash of unbounded input into a transient key. That creates unlimited rows in `wp_options` when no object cache exists.

### 8.3 Options, meta, and writes

- Small Customizer values are stored as theme mods, which share one autoloaded option.
- Add theme-specific options with an explicit autoload flag: `update_option( 'acme_x', $value, false )` unless the value is read on nearly every request. Never store large blobs in options.
- **No database writes on front-end GET renders.** That includes view counters, "last seen" values, and cache warmers. A view counter belongs in a `Classes\{Feature}` class as a REST POST beacon sent from JavaScript after load. It is validated (published post of an allowed type), cookie-gated, and kept out of the template.
- Never call `add_option()`, `update_option()` or `flush_rewrite_rules()` on every request.

### 8.4 Scripts and styles

- **Register once, enqueue conditionally.** Site-wide assets live in `Core\Assets`. Page assets live in the page class and return early unless `is_page_template()`, `is_singular()`, `is_post_type_archive()` or `is_front_page()` matches.
- **Classic scripts:** `wp_enqueue_script( $handle, $src, $deps, acme_asset_version( $path ), array( 'strategy' => 'defer', 'in_footer' => true ) )`. Use `async` only for independent scripts.
- **ES modules:** use `wp_enqueue_script_module( 'acme-home', acme_asset_url( 'assets/scripts/home.js' ), array(), acme_asset_version( 'assets/scripts/home.js' ) )`, available since 6.5. Never rewrite tags through `script_loader_tag` to add `type="module"`. Modules can't use `wp_localize_script()`. Pass data with the `script_module_data_{$module_id}` filter (6.7+), which returns an array, and read it in JavaScript with `JSON.parse( document.getElementById( 'wp-script-module-data-acme-home' ).textContent )`.
- **Passing data to classic scripts:** `wp_add_inline_script( $handle, 'window.acmeX = ' . wp_json_encode( $data ) . ';', 'before' )`. If you use `wp_localize_script()`, call it only after the handle is registered or enqueued, because otherwise it silently fails.
- **Dependencies:** declare jQuery only as a dependency of a script that needs it. Never `wp_enqueue_script( 'jquery' )` site-wide. Prefer vanilla JavaScript. A module can't depend on a classic script.
- Load `comment-reply` only when `is_singular() && comments_open() && get_option( 'thread_comments' )`.
- Before enqueueing, verify the file exists at the exact path. A 404 asset still costs a request.
- Inline CSS goes through `wp_add_inline_style()`. Inline JavaScript goes through `wp_add_inline_script()`. No raw `<style>` or `<script>` blocks in templates or `admin_footer` callbacks. For ACF admin JavaScript, enqueue on `acf/input/admin_enqueue_scripts`.
- Version built files with `acme_asset_version()` (file mtime) and vendor files with the library version.
- Use `wp_style_add_data( $handle, 'rtl', 'replace' )` only after enqueueing that handle, and only if the `-rtl.css` file exists.

### 8.5 Images

- Output images with `wp_get_attachment_image( $id, 'acme-{size}' )`, `the_post_thumbnail( 'acme-{size}' )`, or `get_the_post_thumbnail()`. These add `width`, `height`, `srcset`, `sizes`, `decoding="async"`, and lazy-loading automatically. Since 6.3, core also gives the first large in-content image `fetchpriority="high"` and skips lazy-loading for it, and since 6.7 lazy images get `sizes="auto"`.
- Set ACF image fields to return format **ID** (or Array and use `['ID']`), never URL, for anything rendered as `<img>`.
- Don't hand-write `<img src="…">` for media library images. Don't output `'full'` for cards or thumbnails. Don't use inline `style="width:…;height:…"` to force a size. Register the size instead.
- The hero or LCP image is a real `<img>` with `'loading' => false, 'fetchpriority' => 'high'` (§6.3). Don't lazy-load anything above the fold. If a design forces a CSS background for an above-the-fold image, preload it through the `wp_preload_resources` filter with `'as' => 'image'`, `'imagesrcset'` and `'imagesizes'`.
- Static theme images (logo fallbacks, icons) have explicit `width`, `height` and meaningful `alt` text. Inline SVG icons get `aria-hidden="true"`.

### 8.6 Fonts

- Self-host `.woff2` files in `assets/fonts/`, declared with `@font-face` and `font-display: swap` in the CSS source.
- Preload only the one or two critical faces through `wp_preload_resources` (`'as' => 'font', 'type' => 'font/woff2', 'crossorigin' => 'anonymous'`).
- If a third-party font CDN must stay, add `preconnect` through the `wp_resource_hints` filter and enqueue the stylesheet. Never `@import` it from CSS or a template.

### 8.7 Rewrite rules

- Before adding a rewrite rule, check whether core already provides it. Pages already accept `/page/N/`, and CPT archives get pagination through `has_archive`.
- Add custom rules on `init`, and flush only on `after_switch_theme`. Never flush at runtime.

---

## 9. Task playbooks

### 9.1 New theme

1. Create the §3 tree. Write `style.css` (§3.3), `functions.php` (§4), `inc/define-paths.php`, `app/Traits/Singleton.php`, the three `Init.php` registries, and `Core`, `Assets` and `AdminCustomizer`.
2. Write `composer.json` with `"autoload": { "psr-4": { "Acme\\": "app/" }, "files": [ "app/Helpers/helpers.php" ] }` and `"require": { "php": ">=7.4" }`. Run `composer dump-autoload -o`.
3. Write `header.php` (chrome plus `_partials/_site-nav.php`), `footer.php`, `index.php`, `page.php`, `single.php`, `archive.php`, `search.php`, `404.php`, and `template-parts/content-none.php`.
4. Register image sizes and menus in `Core::setup()`.
5. Run §11.

### 9.2 Add a page template

1. Create `page-{name}.php` with a `Template Name:` header (§6.1). `{name}` must not equal a page slug.
2. Create `template-parts/content-{name}.php` (§6.2).
3. Create `app/Pages/{Name}.php` with a `TEMPLATE` constant, data getters, `enqueue_assets()` gated on `is_page_template( self::TEMPLATE )`, and any endpoints (§5.6). Add it to `Pages\Init::CLASSES`.
4. Put page JavaScript in `assets/scripts/{name}.js`, enqueued only by that class.
5. If ACF is used, save field groups to `acf-json/` with the location rule "Page Template is {Template Name}".

### 9.3 Add a custom post type

1. Choose ACF JSON or code registration (§5.7). Never both.
2. Create `app/PostTypes/{Type}.php` with a `POST_TYPE` constant and add it to `PostTypes\Init`.
3. Add `archive-{type}.php` and `template-parts/single/content-{type}.php` if it has public views.
4. Shared queries for the type go in this class, bounded and using `format_*()`.
5. Resave permalinks once, or switch themes, to trigger the `after_switch_theme` flush. Never call `flush_rewrite_rules()` in code paths that run per request.

### 9.4 Add an endpoint

1. Decide the row in §7.3.
2. Public read: write a REST GET route (§5.6, §7.4). Write: use REST with `permission_callback` and a nonce, or harden an admin-ajax handler (§7.5).
3. Bound every number, allowlist every enum, and query only published content for public routes.
4. Pass the URL to JavaScript with `rest_url()` (§8.4). Render the response safely (§7.4).

### 9.5 Add a Customizer setting

Add the section, setting and control in `AdminCustomizer::register()` with the full §7.7 argument set. Read the value with `get_theme_mod( 'key', $default )` and escape it at output.

### 9.6 Refactor or review existing code

Go through §10 top to bottom against the files in scope. Fix what you were asked to touch, and list the rest with `file:line` references in your report. Don't change saved keys (§1).

---

## 10. Weak patterns and their replacements

These patterns appeared in the source theme. Never write them, and replace them when you touch them.

| Don't | Do instead |
|---|---|
| `get_instance()` copied into every class, public constructors, `new Homepage()` in templates | `Singleton` trait, protected constructor, `::get_instance()` only (§5.1) |
| Bootstrap calls hidden in `inc/template-functions.php` | Init calls at the end of `functions.php` (§4) |
| `require __DIR__ . '/vendor/autoload.php'` unguarded | Guarded require plus fallback autoloader (§4) |
| Customizer `add_setting()` without `sanitize_callback`; image controls storing URLs | Full argument set; media control storing an ID (§7.7) |
| `echo __( $var, 'td' )`, `esc_html__( $field, 'td' )` | `echo esc_html( $var )` (§7.1) |
| `<?php echo $hero_title; ?>`, `url(<?php echo $img; ?>)`, `<?php esc_attr( $x ); ?>` | Context escaping with `echo`; `<img>` for hero images (§6.3, §7.1) |
| `$_GET['x']` read raw in templates, echoed with `ucfirst()` | `acme_query_param()` + allowlist + `esc_attr()` |
| Request-controlled `per_page` (including `-1`) in public handlers | Schema `maximum` + `min( max() )` clamp |
| Public read-only AJAX requiring a nonce; nopriv handlers without validation | REST GET, schema args, `__return_true` permission (§7.3) |
| `wp_localize_script()` before the handle exists | Register first, or `wp_add_inline_script()` (§8.4) |
| `script_loader_tag` filter rewriting to `type="module"` | `wp_enqueue_script_module()` + `script_module_data_{id}` |
| `jquery` and `home.js` enqueued on every page; `is_page( 'slug' )` gates | Owning-class conditional enqueue via `is_page_template()` and similar |
| Enqueueing `/js/navigation.js` when the file lives elsewhere | Verify paths; all JavaScript in `assets/scripts/` |
| `//unpkg.com/aos@next/…`, Google Fonts `@import` | Pinned `assets/vendor/`, self-hosted fonts |
| Homepage carousel and hero queries in `header.php` for every page | Fetch in the template part that renders them (§8.1) |
| Navigation markup duplicated in four places | One `_partials/_site-nav.php` |
| `include_once THEME_PARTIALS . '/_hero.php'` with leaked variables | `get_template_part( …, null, $args )` (§6.3) |
| `posts_per_page => -1` + four `EXISTS` meta clauses | Bounded query; taxonomies for filters (§8.1) |
| `wp_get_post_terms()` inside loops | `get_the_terms()` |
| `get_term( $post_id, 'location' )`, `get_the_content( $id )`, `is_archive( 'cpt' )` | `get_the_terms( $post, 'location' )`, `get_post_field( 'post_content', $id )`, `is_post_type_archive( 'cpt' )` |
| The same item array built in three methods | One private `format_*()` (§5.3) |
| Transients holding `WP_Post` objects, with keys that partial invalidation misses | Rely on core query cache; fixed keys, plain data (§8.2) |
| Post views incremented during template render (GET) | REST POST beacon in `Classes\` (§8.3) |
| Unprefixed globals (`limit_character()`, `days_left()`); a guard `function_exists( 'get_job' )` around `get_jobs()` | `acme_*` names; guard name equals function name |
| `substr()` truncation (breaks multibyte) | `acme_truncate()` / `wp_trim_words()` |
| `wp_redirect( home_url() )` without a safe-host check | `wp_safe_redirect()` + `exit` |
| Custom `WP_ENV` constant | `wp_get_environment_type()` |
| `define( 'X_API_BASE', get_home_url() . '/wp-json/…' )` | `rest_url( ACME_REST_NAMESPACE . '/…' )` at runtime |
| `<script>` printed from `acf/input/admin_footer` with `json_encode` | Enqueued script + `wp_add_inline_script()` + `wp_json_encode()` |
| Mutating `$wp_post_types` and `$menu` to relabel Posts | `post_type_labels_post` filter with translated labels |
| Bare template with its own `<html>`, hard-coded `<link>` and no `wp_head()` | `wp_head()` and `wp_footer()` always; enqueue styles |
| `Requires PHP: 5.6` on code using PHP 7 syntax; stale `Tested up to` | Accurate headers (§3.3) |
| Commented-out code blocks left in classes and registries | Delete them |

---

## 11. Pre-finish checklist

Run this before reporting any task as done. Report each failed item with the command output.

1. **Lint:** `php -l` on every changed PHP file. If the project has `phpcs.xml.dist`, run `vendor/bin/phpcs` on changed files. Exclude `WordPress.Files.FileName` for `app/`, because PSR-4 file names are intentional.
2. **Structure:** new code sits in the §3.1 location, the class is registered in its `Init.php`, the file starts with `defined( 'ABSPATH' ) || exit;`, and every global symbol is prefixed.
3. **Escaping:** grep the diff for `echo`, `print`, `<?=` and `printf`. Every dynamic value is escaped for its context, and no translation function receives a variable.
4. **Input:** every superglobal read uses `wp_unslash()` plus a sanitizer, enums are allowlisted, and numbers are clamped. No `-1` or unbounded value comes from a request.
5. **Authorization:** every state change has a nonce **and** a capability check, every REST route has a `permission_callback` and typed `args`, and no state change happens on GET.
6. **SQL:** any `$wpdb` call is prepared and cached, and no input is interpolated.
7. **Queries:** nothing in header, footer or constructors fetches page data, queries are bounded, no `wp_get_post_terms()` runs in loops, and pagination flags are correct.
8. **Assets:** view source on an affected page and on an unrelated page. New assets load only where needed, use `defer` or a module, have file versions, return no 404s, and nothing loads from unpinned CDNs.
9. **Images:** media is output through `wp_get_attachment_image()` with registered sizes, and the hero has `fetchpriority="high"` without lazy-loading.
10. **Resilience:** with `WP_DEBUG` and `WP_DEBUG_LOG` on, load each affected template. `debug.log` gets no new notices, including the 6.7 early-translation notice. Deactivate ACF briefly, if used: there are no fatals.
11. **Endpoints:** call each new route with a valid request (200), an out-of-range or invalid parameter (400), and, for protected routes, no auth (401 or 403).
12. **Headers and versions:** `style.css` `Version` bumped if assets changed, and `Requires PHP` and `Requires at least` still accurate.
13. **Report:** list files changed, any §10 patterns seen but left in untouched files, and any checklist item you couldn't run.
