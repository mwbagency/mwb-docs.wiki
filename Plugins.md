Some functionality within the base theme is more likely to be disabled/enabled on a per-site basis. For these situations you'll likely find them packaged up as an "MWB plugin". These are essentially a PHP class that gets instantiated and may also come with some styling, scripting and Twig templates too.

## Full list
- [AdvancedCustomFields](AdvancedCustomFields) (this is a required plugin and cannot be disabled)
- [AdvancedForms](AdvancedForms) (deprecated in favour of Gravity Forms for new projects)
- [Analytics](Analytics)
- [Coreprint](Coreprint)
- [CookieConsent](CookieConsent)
- [GravityForms](GravityForms)
- [Iubenda](Iubenda)
- [Leaflet](Leaflet)
- [LoginPage](LoginPage)
- [Modals](Modals)
- [PostForms](PostForms)
- [RankMath](RankMath)
- [Share](Share)
- [Social](Social)
- [WooCommerce](WooCommerce) 
- [WooCommerceNotices](WooCommerceNotices) 
- [WooCommerceSubscriptions](WooCommerceSubscriptions) 
- [WooCommerceTracking](WooCommerceTracking) 
- [WooCommerceWishlist](WooCommerceWishlist) 
- [Yoast](Yoast) (note that we typically use Rank Math instead of Yoast in new projects)

## Usage
These are enabled via the `mwb/plugins/list` filter. E.g.:

```
/**
 * Alter enabled site plugins
 * (make sure to only enable ones you need)
 */
add_filter( 'mwb/plugins/list', function( array $plugins ): array {
    return [
        'Analytics',
        'CookieConsent',
        'GravityForms',
        'LoginPage',
        'PostForms',
        'RankMath',
        'Share',
        'Social',
    ];
}, 10, 1 );
```