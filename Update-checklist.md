When an update happens, the following things need to be tested/checked:

### Plugins
###### WP-Syntax
Change the logic for escaping html entities

    if ( $escaped != 'false' ) $code = htmlspecialchars_decode( $code );