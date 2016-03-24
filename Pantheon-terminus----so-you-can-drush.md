Install terminus: 
```curl https://github.com/pantheon-systems/terminus/releases/download/0.11.0/terminus.phar -L -o /usr/local/bin/terminus && chmod +x /usr/local/bin/terminus```

`terminus auth login`

Type in your pantheon email and password. 

`terminus sites aliases`

When you run `drush sa` it'll show you all the site aliases that were imported from Pantheon.

So, for example, you can do `drush @pantheon.site-name.dev uli`

Replace site-name with the site, and dev with whatever particular branch of the site you want to uli into.

Some drush commands will give you weird php errors unless you add `--strict=0` at the end.

(Many thanks to Jaymz, who is quoted here almost verbatim.)