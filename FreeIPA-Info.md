# One useful thing to do is to add an altname to an ldap certificate to you can just point things to ldap.example.net

See [https://pagure.io/freeipa/issue/7726](https://pagure.io/freeipa/issue/7726) to see some help on doing this.

# Cleaning out old replication agreements

Sometimes a whole bunch of weird errors start happening when re-installing replicas. Do the following on a working IPA server after the old replica has been deleted from trust agreements and it is deleted from hosts (https://ipa.example.net/ipa/ui/#/e/host/search https://ipa.example.net/ipa/ui/#/e/server/search https://ipa.example.net/ipa/ui/#/p/topology-graph ).

```bash
ipa-replica-manage list-ruv --verbose
ipa-replica-manage clean-dangling-ruv
ipa-replica-manage list-ruv --verbose
```

to clean them up. See https://www.freeipa.org/page/V4/Manage_replication_topology_4_4/Test_Plan#Test_case:_ipa-replica-manage_clean-dangling-ruv_in_a_multi-CA_setup for more info.
