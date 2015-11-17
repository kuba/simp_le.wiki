## Restart httpd after renewal

```shell
#!/bin/sh
domain="example.com"
cmd="md5sum *.pem"
prev=$($cmd)
simp_le -d ${domain}:/var/www/html \
  -f key.pem -f cert.pem -f fullchain.pem && \
  [ $prev != $($cmd) ] && service nginx reload || echo "No renewal"
```

(example for nginx on Debian)

https://github.com/kuba/simp_le/pull/7 might simplify above process greatly

## Remote server

```shell
#!/bin/sh
ssh root@example.com "mkdir -p /var/www/html/.well-known/acme-challenges; \
  chown $USER /var/www/html/.well-known/acme-challenges"
sshfs example.com:/var/www/html public_html
simp_le -d example.com:public_html ...
```
## Importing data from the official letsencrypt client

If you were previously using https://github.com/letsencrypt/letsencrypt, you can easily import existing data:

```shell
#!/bin/sh
domain="example.com"
mkdir import
cd import
cp /etc/letsencrypt/accounts/*/directory/*/private_key.json account_key.json
# skip following 2 lines if you want fresh new certs
cp /etc/letsencrypt/live/${domain?}/*.pem .
mv privkey.pem key.pem
simp_le -d ${domain?}:/var/www/html \
  --account_key_size 2048 \
  -f key.pem -f cert.pem -f fullchain.pem
```

For some reason [a07bd1f](https://github.com/kuba/simp_le/commit/a07bd1f057b1e7e72ef89311da4790c2f97a5ec8) fails with `-f chain.pem -f fullchain.pem`: 
```
(venv)root@le:~/simp_le/import# simp_le -d ${domain?}:/var/www/html -f key.pem -f cert.pem -f fullchain.pem -f chain.pem
Traceback (most recent call last):
  File "/root/simp_le/venv/bin/simp_le", line 9, in <module>
    load_entry_point('simp-le==0.0.0', 'console_scripts', 'simp_le')()
  File "/root/simp_le/simp_le.py", line 845, in main
    _main(cli_args)
  File "/root/simp_le/simp_le.py", line 835, in _main
    if _valid_existing_data(args.ioplugins, args.vhosts, args.valid_min):
  File "/root/simp_le/simp_le.py", line 731, in _valid_existing_data
    existing = _load_existing_data(ioplugins)
  File "/root/simp_le/simp_le.py", line 721, in _load_existing_data
    assert existing_data == getattr(data, component)
AssertionError
```