register_post_meta( string $post_type, string $meta_key, array $args )

When registering a meta field, add an underscore before it to prevent it from showing up in the custom fields meta box (Classic Editor only).

my_custom_field => _my_custom_field