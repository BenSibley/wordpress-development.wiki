
# Post object data

The following are the fields for the WP_Post object. These are the fields available when calling `get_post()` or using WP_Query.

```
[ID] =>
[post_author] =>
[post_date] => 
[post_date_gmt] => 
    [post_content] => 
    [post_title] => 
    [post_excerpt] => 
    [post_status] =>
    [comment_status] =>
    [ping_status] => 
    [post_password] => 
    [post_name] =>
    [to_ping] => 
    [pinged] => 
    [post_modified] => 
    [post_modified_gmt] =>
    [post_content_filtered] => 
    [post_parent] => 
    [guid] => 
    [menu_order] =>
    [post_type] =>
    [post_mime_type] => 
    [comment_count] =>
[filter] =>
```

When using `wp_insert_post()` there are actually a few additional fields available. They are:

```
post_category
tags_input
tax_input
meta_input
post_content_filtered
import_id
```