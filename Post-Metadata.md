Post Metadata standards for general use across multiple post types.

## Current Standards

* [Date/Time](https://github.com/justintadlock/content-type-standards/wiki/Post-Metadata:-Date-Time)

## General naming standards for post metadata keys

* Meta keys should be all lowercase letters or numbers (`metakey` rather than `Metakey`).
* Meta keys should also be prefixed with the post type name with exceptions for longer post type names (`{$post_type}_thing`).
* If the meta key is intended to be used across multiple post types, ***NO*** `{$post_type}` prefix should be used.
* Multiple words should be split with an underscore (`{$post_type}_thing_a`).

### Meta data keys and the `_`/underscore _Prefix_

Using a meta name/key like `_my_meta_name`, _hides_ the meta key from _every_ user as it does **not** appear in the default _Custom Fields_ Metabox. Instead you should use the 4th argument when registering meta data (using `register_meta()`), the `auth_callback` to

* restrict access to meta data for specific user roles
* hide the field from the _Custom Fields_ Metabox when you are **using a Metabox**

Else you will have a _terrible user experience/UX_. The reason is simple: When you register a meta name/key and you use an underscore as first char, you hide it from the user. This is ok as long as there is access to it when you have a special custom Metabox to alter the value. But WordPress is broken if the user has no access to the data anymore. Rule of thumb

> Never use an underscore as first prefix for a meta key. Use the `auth_callback` instead.

Take a look at the source of [`register_meta()`](https://github.com/WordPress/WordPress/blob/f6fd6e09b19d01c6342f0df39ff4fa35983bed8e/wp-includes/meta.php#L1610-L1611):

	if ( is_callable( $auth_callback ) )
		add_filter( "auth_{$meta_type}_meta_{$meta_key}", $auth_callback, 10, 6 );

There is a filter that allows altering the `$auth_callback` (above the 4th) argument (in the functions source). It only triggers when the 4th arg/the callback are set, which is `null` per default and switches to `true`/`false` depending on if there is an underscore as first char present. So when you actually have registered a meta key using `register_meta()`, you should use `__return_false` when you have a Metabox and `__return_true` when you have none (and therefore give access to the data via the Custom Fields default Metabox) via the filter above.

To **restrict access** to a meta key by **role or capability**, you can take a look at the [`map_meta_cap()`](https://github.com/WordPress/WordPress/blob/f6fd6e09b19d01c6342f0df39ff4fa35983bed8e/wp-includes/capabilities.php#L1195-L1225) <sup>[Codex](https://codex.wordpress.org/Function_Reference/map_meta_cap)</sup> function that handles access per role (used by core when registering roles):

	case 'edit_post_meta':
	case 'delete_post_meta':
	case 'add_post_meta':
		$post = get_post( $args[0] );
		$caps = map_meta_cap( 'edit_post', $user_id, $post->ID );
		$meta_key = isset( $args[ 1 ] ) ? $args[ 1 ] : false;
		if ( $meta_key && has_filter( "auth_post_meta_{$meta_key}" ) ) {
			$allowed = apply_filters( "auth_post_meta_{$meta_key}", false, $meta_key, $post->ID, $user_id, $cap, $caps );
			if ( ! $allowed )
				$caps[] = $cap;
		} elseif ( $meta_key && is_protected_meta( $meta_key, 'post' ) ) {
			$caps[] = $cap;
		}
		break;

_(Keep in mind that this only works when you used `post` as *[*capability type**](https://codex.wordpress.org/Function_Reference/register_post_type) when registering a post type.)_

There is the the `auth_post_meta_{$meta_key}` filter that allows very fine grained control over access to a post meta value. Attach callbacks there instead. The arguments are the following:

	 * @param bool   $allowed  Whether the user can add the post meta. Default false.
	 * @param string $meta_key The meta key.
	 * @param int    $post_id  Post ID.
	 * @param int    $user_id  User ID.
	 * @param string $cap      Capability name.
	 * @param array  $caps     User capabilities.

**PROTip:** If you end up in a situation where access to the meta key is actually hidden, you will have to open access to it yourself. As you can see above, there's the [`is_protected_meta()`](https://github.com/WordPress/WordPress/blob/4.2/wp-includes/meta.php#L1600-L1613) function above. It does nothing than returning a boolean flag after it checked if the `_`/underscore prefix is present. Attach a callback to it (like `__return_false`):

	apply_filters( 'is_protected_meta', function( $protected, $meta_key, $meta_type )
	{
		return in_array( $meta_key, [ 'some', 'unlocked', 'underscore', 'prefixed', 'keys', ] );
	}, PHP_INT_MAX, 3 );