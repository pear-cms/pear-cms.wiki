# Learn how to properly install Pear CMS
There are a few requirements that must be met by Pear CMS in order to function properly:
* Composer installed
* Git installed.
* PHP >=7.1.3 installed.
* OpenSSL, PDO, Mbstring, Tokenizer, XML, Ctype, JSON and MySQL PHP modules installed.
* A web server (nginx [configuration](https://github.com/pear-cms/pear-cms/wiki/Nginx-configuration)/apache [configuration](https://github.com/pear-cms/pear-cms/wiki/Apache-configuration)) with a MySQL server set up.

### Step by step guide
1. Open git and `git clone https://github.com/pear-cms/pear-cms.git`.
2. Navigate into `pear-cms`.
3. Rename `.env.example` to `.env` and adjust it with the appropriate information that you use.
4. Execute the SQL queries located in the `sql` folder in your MySQL database.
5. Run **`php artisan key:generate`** in the main **Pear CMS** directory.
6. Navigate to `http://your-domain.com` and explore the wonders of **Pear CMS**.
7. If you encounter file permissions issues you may refer to the following [link](https://laracasts.com/discuss/channels/general-discussion/laravel-framework-file-permission-security).