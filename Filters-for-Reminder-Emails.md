Below is the list of filters which are present in the plugin to edit content in reminder emails.

1. `wcal_reminder_email_qty_header` - Used to edit the column name for the Quantity column in the {{products.cart}} merge tag.

Parameters: string $qty_header - Column Name for Qty.

Example:
```
add_filter( 'wcal_reminder_email_qty_header', 'change_qty_header', 10, 1 );
function change_qty_header( $qty_header ) {
$qty_header = 'Number of Items';
return $qty_header;
}
```

2. `wcal_reminder_email_price_header` - Used to edit the column name for the Price column in the {{products.cart}} merge tag.

Parameters: string $price_header - Column Name for Price

Example:
```
add_filter( 'wcal_reminder_email_price_header', 'change_price_header', 10, 1 );
function change_price_header( $price_header ) {
$price_header = 'Amount';
return $price_header;
}
```

3. `wcal_reminder_email_line_subtotal_header` - Used to edit the column name for the Line Subtotal column in the {{products.cart}} merge tag.

Parameters: string $line_subtotal_header - Column Name for Subtotal

Example:
```
add_filter( 'wcal_reminder_email_line_subtotal_header', 'change_subtotal_header', 10, 1 );
function change_subtotal_header( $line_subtotal_header ) {
$price_header = 'Subtotal';
return $line_subtotal_header;
}
```

4. `wcal_reminder_email_after_product_name` - Used to edit the product name displayed in the Name column in the {{products.cart}} merge tag.

Parameters: 
string $product_name - Product Name to be displayed
object $v - The cart details as shown in WC Cart

Example:
```
add_filter( 'wcal_reminder_email_after_product_name', 'change_product_name', 10, 2 );
function change_product_name( $product_name, $v ) {
$product_id = $v->product_id;
$product_name = get_the_title( $product_id );
return $product_name;
}
```

5. `wcal_reminder_email_qty_value` - Used to edit the column value for the Quantity column in the {{products.cart}} merge tag.

Parameters: 
integer $quantity_total - Qty of the item present in the cart

Example:
```
add_filter( 'wcal_reminder_email_qty_value', 'change_qty_value', 10, 1 );
function change_qty_value( $quantity_total ) {
$quantity_total = ''; // No qty will be displayed.
return $quantity_total ;
}
```

6. `wcal_reminder_email_price_value` - Used to edit the column value for the Price column in the {{products.cart}} merge tag.

Parameters: 
string $item_subtotal - Item Price in `wc_price()` format.

Example:
```
add_filter( 'wcal_reminder_email_price_value', 'change_price_value', 10, 1 );
function change_price_value( $item_subtotal) {
$item_subtotal = ''; // Hide the price.
return $item_subtotal;
}
```

7. `wcal_reminder_email_line_subtotal_value` - Used to edit the column value for the Line Subtotal column in the {{products.cart}} merge tag.

Parameters: 
string $item_total_display - Line Subtotal in `wc_price()` format.

Example:
```
add_filter( 'wcal_reminder_email_line_subtotal_value', 'change_subtotal_value', 10, 1 );
function change_subtotal_value( $item_total_display) {
$item_total_display = ''; // Hide the line subtotal.
return $item_total_display;
}
```

8. `wcal_reminder_email_cart_total_title` - Used to edit the Cart Total title in the {{products.cart}} merge tag.

Parameters: 
string $cart_total_title - Cart Total Title

Example:
```
add_filter( 'wcal_reminder_email_cart_total_title', 'change_total_title', 10, 1 );
function change_total_title( $cart_total_title) {
$cart_total_title = 'Total';
return $cart_total_title;
}
```

9. `wcal_reminder_email_cart_total` - Used to edit the cart total value in the {{products.cart}} merge tag.

Parameters: 
string $cart_total - Cart Total as WC formatted price

Example:
```
add_filter( 'wcal_reminder_email_cart_total', 'change_cart_total', 10, 1 );
function change_cart_total( $cart_total) {
$cart_total = ''; // Hide the cart total.
return $cart_total;
}
```
