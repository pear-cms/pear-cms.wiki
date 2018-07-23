# Easily create a new theme for Pear CMS
1. Open CMD or Terminal, navigate to the root of your Pear CMS installation and enter: `php artisan theme:create <theme name>`
2. Follow the instructions provided.
3. You can now navigate to `resources\themes\<theme name>` and adjust `theme.json` accordingly.
4. Create a new folder in `public\themes\<theme name>` and paste your assets there.
5. You can access all assets in there by using the following: `{{ asset('themes/<theme name>/<asset>) }}` for example the following code ```{{ asset('themes/default/css/bootstrap.min.css') }}```

### Building your views (content)
All views (content) is stored in `resources\themes\<theme name>` and you can refer to the files in `resources\themes\default` of which you must have completed in order for Pear CMS to function properly.

You can take the functions and ideas from the **default** theme in order to create your own kind of themes from that.

### For testing
1. Edit `app\config\themes.php` and change it to the following `'default'           => '<theme name>'`.
2. Pear CMS will now use the views from `resources\themes\<theme name>` so code nicely! 👍 