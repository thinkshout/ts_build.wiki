See also: http://thinkshout.com/blog/2013/01/gabe/drupal-development-la-thinkshout-setting-your-environment/

## Install required packages via HomeBrew

#### First, Homebrew
```bash
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`
```
#### Git
```bash
brew install git
```
#### Drush
```bash
brew install drush
```
#### Composer
```bash
brew install composer
```
#### LAMP
```bash
brew install php55
```

```bash
brew install mysql
```

Or install [MAMP](http://www.mamp.info/en/).
#### Xdebug
```bash
brew install php55-xdebug
```
#### Drupal Code Sniffer
```bash
brew install drupal-code-sniffer
```

## Set up Apache VHosts

#### Create vhosts file

```bash
nano ~/Sites/httpd-vhosts.conf
```
```bash
<Directory "/Users/$user/Sites/">
    Options Indexes MultiViews
    AllowOverride All
    Order allow,deny
    Allow from all
</Directory>

NameVirtualHost *:80

<VirtualHost *:80>
    DocumentRoot "/Users/$user/Sites/site/drupal"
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
127.0.0.1 site.local
```

##Ruby
TODO:

  Optional Ruby stack, needed for Jekyll and Compass

  Ruby via RVM or RBENV.

  brew install rbenv

  or maybe RVM, but RBENV installs cleanly with Homebrew.

  Set ruby version to 2.0.0p247

  Gem install bundler

  Gem install compass

  brew install node
