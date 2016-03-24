Note: The environment_setup.sh script does this for you.

If you don't have it, install terminus with composer:
`composer global require pantheon-systems/terminus`

If you haven't installed any global composer packages yet, make sure this is in your `~/.zshrc`:  
`export PATH=~/.composer/vendor/bin:$PATH`

`terminus auth login`

Follow the directions provided to obtain your machine token. 

`terminus sites aliases`

When you run `drush sa` it'll show you all the site aliases that were imported from Pantheon.

So, for example, you can do `drush @pantheon.site-name.dev uli`

Replace site-name with the site, and dev with whatever particular branch of the site you want to uli into.

Some drush commands will give you weird php errors unless you add `--strict=0` at the end.

(Many thanks to Jaymz for figuring a lot of this out somehow.)

You can find additional Terminus examples here: https://gist.github.com/Greg-Boggs/26a9545e5344d62f8a8e