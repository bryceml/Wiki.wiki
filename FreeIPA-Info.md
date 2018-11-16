## Alt names on certificates

This is about how to add the ldap.example.net alt name to the other certificates but similar technique could be used on other services/servers.

Steps:

  * make sure ldap.example.net exists in dns
  * make sure ldap.example.net exists as a host in freeipa, if not, you can add one by doing ipa host-add ldap.example.net
  * make sure the ldap/ldap.example.net service exists in freeipa, if it is not there you can add it by doing ipa service-add ldap/ldap.example.net
  * make sure that the server you wan to have ldap.example.net be an altname has permission to manage the ldap/ldap.example.net service, you can verify it by using ipa service-show ldap/ldap.example.net and making sure it's listed. If it's not listed, do ipa service-add-host –hosts ipa1.example.net ldap/ldap.examle.net (or another server other than ipa1 if you are doing it for another server).
  * run this on the server that you want to add an altname for: ipa-getcert resubmit -d /etc/dirsrv/slapd-EXAMPLE-NET -n Server-Cert -D ipa1.example.net -D ldap.example.net (or another server other than ipa1 if you are doing it on a different server).

If you are re-installing an ipa server, you will probably have to re-add the server to the service and resubmit the certificate, basically just do the last 2 steps.

You can now point ldap.example.net to any of them and it won't fail tls although make sure to only have it point to one at a time or you could run into problems.

See this link for more info: https://pagure.io/freeipa/issue/7726


## Cleaning out old replication agreements

Sometimes a whole bunch of weird errors start happening when re-installing replicas. Do the following on a working IPA server after the old replica has been deleted from trust agreements and it is deleted from hosts (https://ipa.example.net/ipa/ui/#/e/host/search https://ipa.example.net/ipa/ui/#/e/server/search https://ipa.example.net/ipa/ui/#/p/topology-graph ).

```bash
ipa-replica-manage list-ruv --verbose
ipa-replica-manage clean-dangling-ruv
ipa-replica-manage list-ruv --verbose
```

to clean them up. See https://www.freeipa.org/page/V4/Manage_replication_topology_4_4/Test_Plan#Test_case:_ipa-replica-manage_clean-dangling-ruv_in_a_multi-CA_setup for more info.

## Change CA Master

If the CA Master dies, it is possible to replicate from the CA Slave, you have to change a few configs in order to make the slave a master first.

see: https://www.freeipa.org/page/Howto/Promote_CA_to_Renewal_and_CRL_Master 

## Fixing the search limits on FreeIPA

See this email thread: https://www.redhat.com/archives/freeipa-users/2012-October/msg00205.html

I had to change the anonymous search limits to unlimited in order to see everyone in the web interface. I did the equivalent of running this on ipa1.example.net. The limits were initially set to 2000. I used apache directory studio myself but it is shown here with ldapmodify:
```ldap
ldapmodify -x -D "cn=directory manager" -W
dn: cn=anonymous-limits,cn=etc,dc=example,dc=net
changetype: modify
replace: nsSizeLimit
nsSizeLimit: -1

dn: cn=anonymous-limits,cn=etc,dc=example,dc=net
changetype: modify
replace: nsLookThroughLimit
nsLookThroughLimit: -1
```
The above commands don't change ldap search limits (When not using the ipa tools and using generic ldap tools instead) for bound users, such as admins. You can get around these on a per user basis with:
```ldap
ldapmodify -x -D "cn=directory manager" -W
dn: uid=[Insert Username Here],cn=users,cn=accounts,dc=example,dc=net
changetype: modify
add: nsSizeLimit
nsSizeLimit: -1
```
Other per user attributes are:
```ldap
ldapmodify -x -D "cn=directory manager" -W
dn: uid=[Insert Username Here],cn=users,cn=accounts,dc=example,dc=net
changetype: modify
add: nsLookThroughLimit
nsLookThroughLimit: -1

dn: uid=[Insert Username Here],cn=users,cn=accounts,dc=example,dc=net
changetype: modify
add: nsTimeLimit
nsTimeLimit: -1

dn: uid=[Insert Username Here],cn=users,cn=accounts,dc=example,dc=net
changetype: modify
add: nsIdleTimeout
nsIdleTimeout: -1
```

Several other limits that I have found are:

```ldap
dn: cn=config,cn=ldbm database,cn=plugins,cn=config
nsslapd-idlistscanlimit
nsslapd-lookthroughlimit
nsslapd-rangelookthroughlimit

dn: cn=default instance config,cn=chaining database,cn=plugins,cn=config
nsslapd-sizelimit
nsslapd-timelimit

dn: cn=config
nsslapd-anonlimitsdn: cn=anonymous-limits,cn=etc,dc=example,dc=net
```
