A certificate from [Let's Encrypt](https://letsencrypt.org) for the Maltrail dashboard, on Debian or Ubuntu. The machine needs a public name, here `maltrail.example.com`, and port 80 has to be reachable while the certificate is made.

## 1. Get the certificate

```
sudo apt-get install certbot
sudo certbot certonly --standalone -d maltrail.example.com
```

## 2. Give it to Maltrail

Maltrail reads the certificate and its key from one file. Save this as `/etc/letsencrypt/renewal-hooks/deploy/maltrail.sh`. Certbot runs it after every renewal:

```
#!/bin/sh
umask 077
cd /etc/letsencrypt/live/maltrail.example.com || exit 1
cat fullchain.pem privkey.pem > /root/maltrail.pem
maltrail certificate /root/maltrail.pem
```

Then make it executable, run it once and switch HTTPS on:

```
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/maltrail.sh
sudo /etc/letsencrypt/renewal-hooks/deploy/maltrail.sh
sudo maltrail set USE_SSL true
```

`maltrail certificate` is new in Maltrail 4.0. In 3.x put `USE_SSL true` and `SSL_PEM` with the path of the file into `/etc/maltrail.conf`. The user `maltrail` has to be able to read that file, and `sudo systemctl restart maltrail-server` takes it over.

With a web server in front of Maltrail you do not need any of this, see [Behind a reverse proxy](https://github.com/stamparm/maltrail/blob/master/docs/reverse-proxy.md).
