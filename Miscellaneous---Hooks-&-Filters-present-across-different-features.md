### Change the URL to which the plugin redirects once a user unsubscribes:

```
function change_redirect( $url ) {
	$url = get_permalink( wc_get_page_id( 'shop' ) ); // Redirect to the Shop page.
	return $url;
}
add_filter( 'wcal_unsubscribe_redirect', 'change_redirect', 10, 1 );
```

***
