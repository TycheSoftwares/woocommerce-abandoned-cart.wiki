The below hook can be used to change the recipient of the recovery email which is sent when WooCommerce->Abandoned Carts->Settings->Email admin On Order Recovery is enabled.

`wcal_send_recovery_email_to` - Change the recipient of the email sent to the site admin on cart recovery.

Example:
```
add_filter( 'wcal_send_recovery_email_to', 'change_recovery_email_recipient', 10, 1 );

function change_recovery_email_recipient( $email_recipient ) {
$email_recipient = 'shop_manager@shop.com,assistant_manager@shop.com';
return $email_recipient;
}
```
