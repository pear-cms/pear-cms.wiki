**Locate to: apache\conf\extra\httpd-vhosts.conf**.

This is the standard Apache configuration file that can be used for Pear CMS. **Remember to adjust it accordingly**.
```
<VirtualHost *:80>
 	DocumentRoot "C:/<full-path-to-pearl-cms>/public"
 	ServerAdmin email@domain.com
</VirtualHost>
```