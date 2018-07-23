# How to translate and add a new language option to Pear CMS
Language barriers can be a major issue to many and Pear CMS would like to allow you to engage your players in every possible way and in order to do that we also need to get rid of the language barriers and in order to do that we have added localization support for Pear CMS - and getting it translated into your language is very easy!

### Using French (FR) as an example below.
1. Open up the following file: `config\app\languages.php`
2. Inside the file, you will see the following content (on stock):
`
return [
    'en' => 'English',
    'sv' => 'Swedish',
];
`
3. To allow Pear CMS to recognize your new language, we will add French as an example below.
`
return [
    'en' => 'English',
    'sv' => 'Swedish',
    'fr' => 'Français',
];
`
4. Then duplicate the folder from `resources\lang\en` and rename it to `resources\lang\fr`.
5. Open each and every file and translate them like the following pattern **global_term** => **translated_term** to simplify the process: `'menu_language_description'               => 'Passez à l'une des langues ci-dessous.'`

