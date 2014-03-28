## Create a Local Drupal Build

```bash
mysql -h localhost -u $dbuser -p
```

```sql
CREATE DATABASE site
```

```bash
mkdir site
```
```bash
cd site
```
```bash
git clone git@github.com:thinkshout/ts_build.git site_distro
```

```bash
cd site_distro
```
```bash
./scripts/build.sh ../drupal $dbuser $dbpass #dbname
```

## System

TODO: Setup vhosts for apache

TODO: Setup hosts file

## Theming

Install Zen base theme.

[zen](https://drupal.org/project/zen)