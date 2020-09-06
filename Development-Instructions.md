Get the repository.

    git clone https://github.com/kyzn/PRC && cd PRC

Install dependencies.

    sudo apt-get install memcached sqlite3 libssl-dev zlib1g-dev
    curl -L http://cpanmin.us | perl - App::cpanminus
    cpanm Carton Starman App::Sqitch DBD::SQLite
    cpanm DDP LWP::Protocol::https JSON::XS
    carton install

Build database. Leave it in `sqitch/` folder.

    cd sqitch
    sqitch deploy db:sqlite:prc.db

To get actual users, you will need to set up a GitHub app for Development purposes only. 
 - Go to https://github.com/settings/applications/new to create a new GitHub OAuth app.
 - Make sure the callback url points to localhost (eg: `http://localhost:3000/callback`)
 - Note your `Client ID` and `Client Secret`.

Run all tests. (This is WIP)

    carton exec prove -lmv t/*

Run dependencies.

    service memcached start

Run the app locally. Copy your Client ID and Client Secret.

    CLIENT_ID=... CLIENT_SECRET=... DBIC_TRACE=1 carton exec script/prc_server.pl -r -d

Or run with secrets.yml

    DBIC_TRACE=1 carton exec script/prc_server.pl -r -d