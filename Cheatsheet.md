Add a new model. Create new result classes. Note that while this command is quite helpful when adding new tables, it adds a lot of comments and remove some of existing functionality. Use with caution, don't commit blindly.

    script/prc_create.pl model PRCDB DBIC::Schema PRC::Schema create=static components=TimeStamp dbi:SQLite:prc.db on_connect_do="PRAGMA foreign_keys = ON"

Uninstall nginx and cleanup.

    apt purge -y nginx nginx-common && apt autoremove -y

Restart nginx.

    systemctl reload nginx

Check for nginx config syntax.

    sudo nginx -t

Add this to nginx config to serve static files off of nginx.

    location /static {
      root /root/PRC/root;
    }

Install exactly the CPAN module versions that was installed on dev (via cpanfile.snaphot).

    carton install --deployment

Get Standalone HTTPS Certificate.

    apt install certbot
    certbot certonly --agree-tos -m=email@address.com --non-interactive \
      --standalone --preferred-challenges http -d pullrequest.club

Run with starman, with SSL.

    CLIENT_ID=xxxx CLIENT_SECRET=yyyy \
      perl -Ilocal/lib/perl5 -Ilib local/bin/starman --enable-ssl \
      --ssl-key-file=/etc/letsencrypt/live/pullrequest.club/privkey.pem \
      --ssl-cert-file=/etc/letsencrypt/live/pullrequest.club/fullchain.pem \
      prc.psgi