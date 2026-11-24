* and others in the [Configuration][] subsection.

All of these tasks are available both as a web application and through a
[REST API][]. Their usage is described in the *Configuration* subsection.

## Accessing the administration panel

The administration panel is part of the unified [User Web interface][], so you
use it in the same way as the rest of the GUI. There are two ways to access it:

1. through the Onezone service interface (the default),
2. through the Emergency Interface (for emergencies only).

### Access via Onezone service interface

This is the default and recommended method. Log in to Onezone with your user
account as usual, open the **CLUSTERS** tab and select the **@insert serviceUpper** cluster.

When you open a cluster in the **CLUSTERS** tab, the GUI connects behind the
scenes to the Onepanel service deployed in that cluster. You still work in the
unified Onezone interface, which only serves the UI files. Onepanel contacts
Onezone in the background to validate your credentials, so it does not need a
separate account for you. Your access is governed by your cluster membership and
privileges (see [Managing access to the administration panel][]).

![screen-onepanel-hosted][]

This method may be unavailable if there are problems with the system, for
example when the Onezone service is down. In such cases, use the emergency
interface.

### Access via Emergency Interface

The emergency interface is intended only for emergencies in which logging in
through Onezone is not possible, for example when the Onezone service is
unavailable or you have lost access because of incorrect membership or privilege
settings. Do not use it for everyday administration.

The emergency interface is usually located at `https://**@insert domain**:9443`,
where `**@insert domain**` is the **@insert serviceUpper** domain. You can also open it
using the IP address of one of the cluster nodes. This is useful if port 9443 is
not exposed publicly and you must connect from a VPN or an intranet.

Click **Sign in to emergency interface** and provide the [emergency passphrase][].

::: tip NOTE
In this mode, your session is not related to any Onezone user. You act as the `root`
account of Onepanel, which has all rights. Each Onepanel (Oneprovider and Onezone)
has its own `root` account.

Because you are not in the unified Onezone GUI, the interface is limited to the
administration panel of this cluster. You cannot navigate to other Onedata
resources, such as spaces or groups.
:::

![screen-onepanel-emergency-login][]

#### Emergency passphrase

The emergency passphrase is a secret that was set during the installation of the
**@insert serviceUpper** cluster. It lets you enter the administration panel when you cannot
use your Onezone user account.

::: warning
Avoid using the emergency interface and keep the passphrase secret. Anyone who
knows it gets full control of the cluster, so leaking it can lead to
unauthorized access by third parties and data loss.
:::
