# :boom: Starward WooCommerce

> The original React decoupled WordPress boilerplate with added WooCommerce integration :tada:

## Getting started

### WordPress WooCommerce CMS Backend
- Create a project directory for your WordPress / WooCommerce CMS following instructions found here: https://github.com/birdbrain/wooward_wp

### React frontend
- Create a project directory for your React frontend following instructions found here: https://github.com/distilagency/starward, with the exception of pulling from the `woocommerce` branch, and adding the configuration variables found below.

#### Additional Client App Config Variables

```
// WooCommerce
export const WOOCOMMERCE_ENABLED = true;
export const SHOP_SLUG = 'shop';
export const SHOP_PRODUCTS_SLUG = 'product';
export const SHOP_CART_SLUG = 'cart';
export const SHOP_CHECKOUT_SLUG = 'checkout';
```

#### Additional Server Config Variables

```
// Used for authed WooCommerce api endpoints, should be replaced by REST API key pair
export const WP_AUTH = new Buffer.from('{User}:{Password}').toString('base64');
```