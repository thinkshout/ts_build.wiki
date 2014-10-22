When debugging issues with cron running on page access (poor man's cron) note that drush vget will always say cron_safe_threshold is 0 since drush itself overrides that. Gotta look in the DB or in the UI to see the actual setting.

https://github.com/drush-ops/drush/issues/833