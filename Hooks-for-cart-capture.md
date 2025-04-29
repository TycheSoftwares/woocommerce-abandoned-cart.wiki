Below are the hooks which are available for cart capturing.

**Restrict registered user cart from being captured**

`wcal_restrict_user` - Used to restrict abandoned carts for a particular user from being captured.

Parameters:

boolean $wcal_user_restricted - true - Restrict| false - Do not restrict.

integer $user_id - Registered User ID

Example
```
add_filter( 'wcal_restrict_user', 'restrict_admin_carts', 10, 2 );
function restrict_admin_carts( $restrict, $user_id ) {
$user_meta  = get_userdata( $user_id );
$user_roles = $user_meta->roles;

if( in_array( 'administrator', $user_roles ) ) {
$restrict = true;
}
return $restrict;
}
```
The above will ensure that the plugin will not capture carts abandoned by users with administrator access.

`wcal_abandoned_cart_user_email` - prevent spam or bot-triggered carts from cluttering your abandoned cart records.

```
add_filter( 'wcal_abandoned_cart_user_email' ,'wcal_abandoned_cart_user_email_callback',10, 2 );
function wcal_abandoned_cart_user_email_callback ( $billing_email_restriction , $billing_email ) {
	``$billing_email_restriction = preg_match("/(storebotmail)/i", $billing_email ) ? true : false;
return $billing_email_restriction;

}
```