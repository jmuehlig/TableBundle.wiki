The TableBundle is a powerful bundle for the Symfony2 PHP Framework, that will simplify the usage of tables in your application. 
You can create tables, based on entities, stored at your database, or normal doctrine queries, and you haven't worry about rendering, pagination or how to sort your table.
Further, you can create filter, based on the columns of your table.

This documentation should help you, to use the TableBundle.

# Installation
1. Add `"jgm/tablebundle": "1.0.*",` to the `require` section of your `composer.json`.
2. Add `new JGM\TableBundle\JGMTableBundle()` to the `$bundles` array in the `registerBundles` function of your `AppKernel.php`.
3. Use the bundle :-).