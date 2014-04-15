@todo Details on setting up Pantheon and making first push to Pantheon.

## Create a Local Drupal Build on OS X

```bash
mysql -h localhost -u $dbuser -p
```
```sql
CREATE DATABASE site
```
```bash
mkdir ~/Projects/site
```
```bash
cd ~/Projects/site
```
```bash
git clone git@github.com:thinkshout/ts_build.git site_distro
```
```bash
mv ts_build.info site_distro.info
```
```bash
mv ts_build.install site_distro.install
```
```bash
mv ts_build.profile site_distro.profile
```
```bash
sed -i '' 's/ts_build/site_distro/g' site_distro.info
```
```bash
sed -i '' 's/ts_build/site_distro/g' site_distro.install
```
```bash
sed -i '' 's/ts_build/site_distro/g' site_distro.profile
```
```bash
cd site_distro
```
```bash
./scripts/build.sh ../drupal $dbuser $dbpass $dbname
```

## Set up Apache / Host

#### Create vhosts file

```bash
nano ~/Projects/httpd-vhosts.conf
```
```bash
<Directory "/Users/$user/Projects/">
    Options Indexes MultiViews
    AllowOverride All
    Order allow,deny
    Allow from all
</Directory>

NameVirtualHost *:80

<VirtualHost *:80>
    DocumentRoot "/Users/$user/Projects/site/drupal"
    ServerName site.local
    ServerAlias www.site.local
</VirtualHost>
```

#### Enable vhosts file

```bash
sudo mv /private/etc/apache2/extra/httpd-vhosts.conf /private/etc/apache2/extra/httpd-vhosts.conf.bak
```
```bash
sudo ln -s /Users/$user/Projects/httpd-vhosts.conf /private/etc/apache2/extra/httpd-vhosts.conf
```
```bash
sudo apachectl restart
```

#### Add entry to hosts file

```bash
sudo nano /private/etc/hosts
```
Add the following line:
```bash
127.0.0.1 testsite.local
```

## Theming

Install Zen base theme.

[zen](https://drupal.org/project/zen)