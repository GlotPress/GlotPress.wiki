* `$gpdb` has been replaced with `$wpdb`
* All filters have been prefixed with `gp_`
* GP's API system has been removed
* `gp_json_encode()` has been replaced with `wp_json_encode()`
* `_gp_get_secret_key()`, `_gp_get_salt()`, `gp_salt()`, `gp_hash()`, and `gp_generate_password()` have been removed
* `gp_limit_for_page()` has been removed
* `gp_time_since()` has been replaced with `human_time_diff()`