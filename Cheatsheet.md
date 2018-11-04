Uninstall nginx and cleanup.

    apt purge -y nginx nginx-common && apt autoremove -y

Restart nginx.

    systemctl reload nginx

Install exactly what was installed on dev (via cpanfile.snaphot)

    carton install --deployment    

Get Standalone HTTPS Certificate

    apt install certbot
    certbot certonly --agree-tos -m=email@address.com --non-interactive \
      --standalone --preferred-challenges http -d pullrequest.club

Run with starman, with SSL                                                                                                          

    CLIENT_ID=xxxx CLIENT_SECRET=yyyy \
      perl -Ilocal/lib/perl5 -Ilib local/bin/starman --enable-ssl \
      --ssl-key-file=/etc/letsencrypt/live/pullrequest.club/privkey.pem \
      --ssl-cert-file=/etc/letsencrypt/live/pullrequest.club/fullchain.pem \
      prc.psgi