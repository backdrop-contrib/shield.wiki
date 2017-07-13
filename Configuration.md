## Basic configuration

1. Configure which roles have permission to administer the Shield module at admin/config/people/permissions.

2. Visit admin/config/system/shield to enable authentication.

3. Complete the user and password fields in the 'credentials' section of the Shield configuration page. When the user field is left empty, authentication will be disabled.

## Alternate configuration using settings.php

Alternatively, the user (e.g. 'FOO') and password (e.g. 'BAR') values can be configured via settings.php's $conf array:

```
$conf['shield_user'] = 'FOO';
$conf['shield_pass'] = 'BAR';
```