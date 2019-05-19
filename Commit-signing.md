This is not specific to this project (and could be a short blog post), but still is here for reference for now. It's not necessary for contributing to PRC but is definitely recommended.

- Install GnuPG2

      sudo apt-get install gnupg2

- Generate a new key if you don't have already

      gpg2 --full-gen-key

    - These would be enough: RSA (sign only), 4096, 6m (three months) 

- Copy key ID (Xs in 4096R/XXXXXXXXXX is the ID), then run

      gpg2 --armor --export KEYID

- Paste output to https://github.com/settings/gpg/new

Done!