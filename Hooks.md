# Hooks

Here is the preview of all the hooks in the plugin.

## Models

| Hook  | Type     | Description |
| ----- | -------- | ----------- |
| [ `nwsi_include_order_item_keys_from_database` ](../blob/master/includes/models/class-nwsi-order-item-model.php ) | filter   | Should the plugin try to extract keys from `woocommerce_order_itemmeta` database table and include them in the list of the model's property keys. |
| [ `nwsi_order_item_property_keys` ](../blob/master/includes/models/class-nwsi-order-item-model.php ) | filter   | Add or remove order item's property keys. |
| [ `nwsi_get_order_item_property_key_{property_name}` ](../blob/master/includes/models/class-nwsi-order-item-model.php ) | filter   | Return a value for order item's property. |
| [ `nwsi_include_order_keys_from_database` ](../blob/master/includes/models/class-nwsi-order-model.php ) | filter   | Should the plugin try to extract keys from `postmeta` (filtered by post_type=shop_order) database table and include them in the list of the model's property keys. |
| [ `nwsi_order_property_keys` ](../blob/master/includes/models/class-nwsi-order-model.php ) | filter   | Add or remove order's property keys. |
| [ `nwsi_get_order_property_key_{property_name}` ](../blob/master/includes/models/class-nwsi-order-model.php ) | filter   | Return a value for given order's property. |
| [ `nwsi_include_product_keys_from_database` ](../blob/master/includes/models/class-nwsi-product-model.php ) | filter   | Should the plugin try to extract keys from `postmeta` (filtered by post_type=product OR product_variation) database table and include them in the list of the model's property keys. |
| [ `nwsi_product_property_keys` ](../blob/master/includes/models/class-nwsi-product-model.php ) | filter   | Add or remove product's property keys. |
| [ `nwsi_get_product_property_key_{property_name}` ](../blob/master/includes/models/class-nwsi-product-model.php ) | filter   | Return a value for product's property. |


