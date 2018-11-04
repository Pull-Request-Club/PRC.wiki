Get the repository.

    git clone https://github.com/kyzn/PRC && cd PRC

Install dependencies.

    curl -L http://cpanmin.us | perl - App::cpanminus
    cpanm Carton Starman
    carton install

Build database.

    sqlite3 prc.db < prc.sql

Add a new model.

    script/prc_create.pl model PRCDB DBIC::Schema PRC::Schema create=static components=TimeStamp dbi:SQLite:prc.db on_connect_do="PRAGMA foreign_keys = ON"

Run all tests.

    prove -lmv t/*

Run the app locally.

    CLIENT_ID=... CLIENT_SECRET=... DBIC_TRACE=1 script/prc_server.pl -r -d