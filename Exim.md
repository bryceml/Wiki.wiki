## Add Recieved-SPF Headers without acting on them.
You must have spf-tools-perl installed for this to work.

This goes at the end of the CHECK_RCPT_SPF acl in the acl_check_rcpt section,
also known as acl/30_exim4-config_check_rcpt

This is my acl for adding a Received-SPF header to email in exim4 on debian:

```
  warn
    add_header = Received-SPF: ${run{/usr/bin/spfquery.mail-spf-perl --ip \
                  ${quote:$sender_host_address} \
                  ${if def:sender_address_domain \
                      {--scope mfrom --id ${quote:$sender_address}}\
                      {--scope helo --id ${quote:$sender_helo_name}}}}\
                         {pass}{${if eq {$runrc}{1}{fail}\
                                {${if eq {$runrc}{2}{softfail}\
                                 {${if eq {$runrc}{3}{neutral}\
                                  {${if eq {$runrc}{4}{permerror}\
                                   {${if eq {$runrc}{5}{temperror}\
                                    {${if eq {$runrc}{6}{none}{Unexpected error in SPF check}}}}}}}}}}}}}\
                               } client-ip=$sender_host_address; \
                               ${if def:sender_address_domain \
                                  {envelope-from=${sender_address}; }{}}\
                               helo=$sender_helo_name
```
