# Printer Configuration

Please refer to the FAQ for printer set up and receipt customisation.
[https://wallacepos.com/faq](https://wallacepos.com/faq)

Please refer to this guide to setup kiosk mode browser printing in Google Chrome (and other chrome based browsers):


# Install Upgrade instructions

## Installation

Please refer to README.md for initial installation

## Upgrading

1. Backup your database and connect the new installation to that database. 
   You can do that by editing /library/wpos/.dbconfig.json with your database values.

2. Go to /admin and login as your admin user, if already logged in, just proceed to step 3.

3. Go to /installer and complete the update wizard.

Note: You can also directly run the upgrade by accessing /installer?upgrade&version=1.3