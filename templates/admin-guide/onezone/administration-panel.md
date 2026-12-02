<!-- @include admin-guide/administration-panel/overview.md
  {
    "serviceUpper": "Onezone"
  }
-->
* installing Onezone using the [docker-compose][],
* [managing certificates][],
<!-- @include admin-guide/administration-panel/access.md
  {
    "serviceUpper": "Onezone",
    "domain": "my.zone.domain.org"
  }
-->
::: tip NOTE
Do not confuse the `root` account with the `admin` user. A Onezone deployment
creates a special `admin` user whose password initially equals the Onezone
emergency passphrase, but it can be changed independently. This is an ordinary
Onezone user account with privileges assigned to it, unlike `root`, which is not a
Onezone user. See [Administrative privileges][] for details.
:::

<!-- @include admin-guide/administration-panel/management.md
  {
    "serviceUpper": "Onezone"
  }
-->
[docker-compose]: ./installation.md

[managing certificates]: ./configuration/web-certificate.md

[Administrative privileges]: ../administrative-privileges.md#the-default-admin-user

<!-- @include admin-guide/administration-panel/screenshots.md
  {
    "screenshotDirectory": "../../../images/admin-guide/onezone/administration-panel"
  }
-->
