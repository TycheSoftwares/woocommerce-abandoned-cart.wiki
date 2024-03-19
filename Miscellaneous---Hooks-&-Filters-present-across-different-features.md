### Change the URL to which the plugin redirects once a user unsubscribes:

```
function change_redirect( $url ) {
	$url = get_permalink( wc_get_page_id( 'shop' ) ); // Redirect to the Shop page.
	return $url;
}
add_filter( 'wcal_unsubscribe_redirect', 'change_redirect', 10, 1 );
```

***
### Modify the number of entries displayed on the Abandoned Orders page

By default 30 entries are displayed on each page. The below filter can be used to modify the same. It is advisable to not display a huge amount of entries on the page to ensure the page load time is not affected. More than 100 is not recommended.

```
function modify_count( $entry_count ) {
       $entry_count = 50;
       return $entry_count;
}
add_filter( 'wcal_abandoned_orders_per_page_count', 'modify_count', 10, 1 );
```

***

