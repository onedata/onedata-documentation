#### Changing the emergency interface passphrase

You can change the emergency passphrase if you suspect that the current one is
no longer secure. This is possible only through the emergency interface of the
administration panel, in the **Clusters > *Cluster name* > Emergency passphrase**
view.

![screen-change-emergency-passphrase][]

## Managing access to the administration panel

Access to the administration panel works like access to any other resource in
Onedata and follows the [Membership model][]. Users who are members of a
**@insert serviceUpper** cluster can access its administration panel, and what they can do
there depends on the privileges assigned to them in the cluster.

The list of members is available in the **Clusters > *Cluster name* > Members**
view. There you can add and remove members and change their privileges. Learn
more in the [cluster members][] chapter.

::: tip
Member settings do not apply to the emergency interface. Signing in with the
emergency passphrase always grants full management rights to the cluster.
:::

<!-- references -->

[toc]: <>

[Emergency Passphrase]: #emergency-passphrase

[cluster members]: configuration/cluster-members.md

[Configuration]: ./configuration/cluster-members.md

[REST API]: ./configuration/rest-api.md

[User Web interface]: ../../user-guide/user-web-interface.md

[Membership model]: ../../user-guide/groups-memberships.md#membership-model-overview

[Managing access to the administration panel]: #managing-access-to-the-administration-panel
