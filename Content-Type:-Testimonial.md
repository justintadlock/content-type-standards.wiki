# Testimonials

This is standard for testimonials and how plugins should handle them. This standard was discussed and decided upon via [#12: Testimonial Standard](https://github.com/justintadlock/content-type-standards/issues/12).

You can find example code for the current standard in the [testimonials directory](https://github.com/justintadlock/content-type-standards/tree/master/testimonials)

## Post Types

* `testimonial`

## Taxonomies

* `testimonial_category`

## Metadata

Note that all metadata doesn't necessarily have to be used by all plugins. This is simply a standard so that plugin authors will know exactly how to name and format their metadata.

### Customer/Client/User Image

The primary method for getting the person's image is to use their email address to display their avatar/Gravatar via the `get_avatar()` function.

* Meta key: `_testimonial_email`
* Meta value: `example@example.com` (email address)

The secondary method of getting a person's image is to use the standard featured image functionality.  Some plugins may opt to only use this method rather than checking for an avatar.  This method should use core WP's featured image functionality.

* Meta key: `_thumbnail_id`
* Meta value: `100` (image attachment ID)

### Testimonial URL

This meta key is for linking to the person who made the testimonial, such as the person's Web site or the Web page where the original testimonial was written.

* Meta key: `_testimonial_url`
* Meta value: `http://example.com` (URL)

## Other data

### Customer/Client/User Name

The post title should serve as the name of the person who made the testimonial.  (Note: filter the `enter_title_here` hook.)

### Testimonial Content

Plugins should use the standard post content field (`post_content`) for storing the testimonial content.

### Testimonial Date

Plugins should use the post date in the case that they want to have specific testimonial dates.

## WordPress Plugins

See [plugins which follow this standard](https://github.com/justintadlock/content-type-standards/wiki/Plugin-Support#testimonials).