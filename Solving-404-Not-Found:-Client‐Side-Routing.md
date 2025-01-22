Refreshing or trying to access URLs with subpaths will return the 404 page.

This is caused by client-side routing, which has been set up with `BrowserRouter` from the `react-router-dom` package.

**Solution:** [Create React App | Serving Apps with Client-Side Routing](https://create-react-app.dev/docs/deployment/#serving-apps-with-client-side-routing)

## Steps

The following steps apply to Apache2 set-up on Ubuntu.
  
**1. Enable the `rewrite` module**
```
sudo a2enmod rewrite
```

**2. Create/edit `.htaccess` at website root**
```
cd /var/www/html
nano .htaccess
```
Add the following lines:
```
Options -MultiViews
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.html [QSA,L]
```

**3. Allow `.htaccess` override**
```
cd /etc/apache2
sudo nano apache2.conf
```

Change the following lines:
```
<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
```
to
```
<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
</Directory>
```

**4. Restart Apache2 service**
```
sudo systemctl restart apache2
```