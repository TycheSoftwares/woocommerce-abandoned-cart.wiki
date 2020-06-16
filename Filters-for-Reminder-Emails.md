Below is the list of filters which are present in the plugin to edit content in reminder emails.

1. `wcal_reminder_email_qty_header` - Used to edit the column name for the Quantity column in the {{products.cart}} merge tag.

Parameters: string $qty_header

Example:
>  add_filter( 'wcal_reminder_email_qty_header', 'change_qty', 10, 1 );
function change_qty( $qty_header ) {
$qty_header = 'Number of Items';
return $qty_header;
}> 

2. `wcal_reminder_email_price_header` - Used to edit the column name for the Price column in the {{products.cart}} merge tag.
3. `wcal_reminder_email_line_subtotal_header` - Used to edit the column name for the Line Subtotal column in the {{products.cart}} nerge tag.
4. `wcal_after_product_name` - Used to edit the product name displayed in the Name column in the {{products.cart}} merge tag.
5. `wcal_reminder_email_qty_value` - Used to edit the column value for the Quantity column in the {{products.cart}} merge tag.
6. `wcal_reminder_email_price_value` - Used to edit the column value for the Price column in the {{products.cart}} merge tag.
7. `wcal_reminder_email_line_subtotal_value` - Used to edit the column value for the Line Subtotal column in the {{products.cart}} merge tag.
8. `wcal_reminder_email_cart_total_title` - Used to edit the Cart Total title in the {{products.cart}} merge tag.
9. `wcal_reminder_email_cart_total` - Used to edit the cart total value in the {{products.cart}} merge tag.

