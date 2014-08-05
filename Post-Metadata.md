Post Metadata standards for general use across multiple post types.

## Current Standards

* [Date/Time](https://github.com/justintadlock/content-type-standards/wiki/Post-Metadata:-Date-Time)

## General naming standards for post metadata

* Meta keys should be all lowercase letters or numbers (`thing` rather than `Thing`).
* Meta keys should be prefixed with an underscore (`_thing`).
* Meta keys should also be prefixed with the post type name with exceptions for longer post type names (`_{$post_type}_thing`).
* If the meta key is intended to be used across multiple post types, no `{$post_type}` prefix should be used.
* Multiple words should be split with an underscore (`_{$post_type}_thing_a`).