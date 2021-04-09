Get the repository.

    git clone https://github.com/kyzn/PRC && cd PRC

Install dependencies.

    # If on macOS, install brew
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    # Then install memcached through brew
    brew install memcached

    # If on a Ubuntu flavored system, use apt-get instead
    sudo apt-get install memcached sqlite3 libssl-dev zlib1g-dev

    # Get latest perl version via perlbrew
    \curl -L https://install.perlbrew.pl | bash
    perlbrew install -j 4 stable
    perlbrew switch $(perlbrew list)
    perlbrew install-cpanm

    # Install CPAN deps
    cpanm Carton Starman App::Sqitch DBD::SQLite DDP LWP::Protocol::https JSON::XS
    carton install

Build database. Leave it in `sqitch/` folder.

    cd sqitch
    sqitch deploy db:sqlite:prc.db

To get actual users, you will need to set up a GitHub app for Development purposes only. 
 - Go to https://github.com/settings/applications/new to create a new GitHub OAuth app.
   - If you previously created an app, you should see it in https://github.com/settings/developers
 - Make sure the callback url points to localhost (eg: `http://localhost:3000/callback`)
 - Note your `Client ID` and `Client Secret`.

Run all tests. (This is WIP)

    carton exec prove -lmv t/*

Run memcached. On ubuntu:

    service memcached start

Or on MacOS:

    memcached start -d

Create a `secrets.yml` file at the root folder of the project that looks like below. CLIENT_ID and CLIENT_SECRET are for the GitHub app. ENC_KEY and HMAC_KEY are 128 bit keys, anything goes. SG_API_KEY is sendgrid key to test sending emails, it's not required otherwise.

    CLIENT_ID: ....
    CLIENT_SECRET: ....
    ENC_KEY: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    HMAC_KEY: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    SG_API_KEY: ....

Then run the app locally:

    DBIC_TRACE=1 carton exec script/prc_server.pl -r -d