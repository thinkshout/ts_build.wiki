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
## Theming

Install Zen base theme.

[zen](https://drupal.org/project/zen)