# 16.04 with nginx, no docker

Install some dependencies.

    add-apt-repository ppa:certbot/certbot
    apt update
    apt install -y gcc libssl-dev make memcached nginx sqlite3
    curl -L http://cpanmin.us | perl - App::cpanminus
    cpanm Carton Starman App::Sqitch

Set up nginx.

    regx="perl -i -pe"
    nconf=/etc/nginx/sites-available/default
    cp $nconf "$nconf.backup"
    chmod a-w "$nconf.backup"
    $regx 's/(\tserver_name) _/$1 pullrequest.club www.pullrequest.club/' $nconf
    $regx 's{try_files \$uri \$uri/ =404}{include fastcgi_params; fastcgi_pass unix:/tmp/prc.socket}g' $nconf
    systemctl reload nginx

Set up firewall.

    ufw enable
    ufw allow 'Nginx Full'

Get your SSL certificate for HTTPS. Redirect 80 to 443 when asked.

    apt install python-certbot-nginx
    certbot --nginx -d pullrequest.club -d www.pullrequest.club

Get the repository.

    git clone https://github.com/kyzn/PRC.git && cd PRC

Start a new DB.

    sqitch deploy db:sqlite:prc.db

More dependencies

    carton install

Run.

    CLIENT_ID=... CLIENT_SECRET=... carton exec script/prc_fastcgi.pl -l /tmp/prc.socket -n 5 -p /tmp/prc.pid -d

Set up monitoring. See [this wiki page](https://github.com/kyzn/PRC/wiki/Monitoring) for details.