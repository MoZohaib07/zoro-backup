Zoro encrypted backups. Decrypt with the passphrase from ~/.config/lifeapp/backup.key (also in your password manager):

  openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -pass pass:PASSPHRASE -in daily/2027-01-02.tar.enc | tar xz
