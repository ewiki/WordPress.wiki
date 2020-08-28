STEPS TO REMOVE PRODUCT META CATEGORIES

1. Open Wordpress admin panel, go to Appearance > Editor 
2. Open function.php theme file
3. Add the following code at the bottom of function.php file
4. Save the changes
5. Refresh the product page, now the description heading is gone.

```remove_action( 'woocommerce_single_product_summary', 'woocommerce_template_single_meta', 40 );```