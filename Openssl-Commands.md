# Openssl Commands

Generate hpkp:

```bash
openssl pkey -in privkey.pem -pubout -outform der|openssl dgst -sha256 -binary|base64
openssl x509 -pubkey -in cert.pem |openssl pkey -pubin -outform der|openssl dgst -sha256 -binary|base64
```

Generate ecdsa key:
```bash
openssl ecparam -genkey -name secp256r1 | openssl ec -out privkey.pem
```

Generate csr for letsencrypt with SAN:
```bash
openssl req -new -sha256 -key privkey.pem -subj "/CN=example.com" -extensions v3_ca -reqexts SAN -config <(cat /etc/ssl/openssl.cnf <(printf "[SAN]\nsubjectAltName=DNS:example.com,DNS:www.example.com")) -out csr.pem -verbose
```

View Certificate:
```bash
openssl x509 -in cert.pem -text -noout
```
