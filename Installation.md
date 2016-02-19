Before starting the installation, please read all instructions.
All relative paths are relative to the root of the installation.

1. If you want to use a separate database for the data of the cash-out operations, create one in your RDBMS.
In any case, note the name of the database you want to use.
2. You need Composer to at least download the dependencies. If you don't already have it go [this page](https://getcomposer.org/download/)
to download it.
3. Deploy the application into your web server.
It can be standard web application folder like `/srv` or `/var/www` but it can also be anywhere you want in the web server.
In all cases,
Move to that folder and run :


    $ cd /installation/folder
    $ git clone https://github.com/hipay/hipay-wallet-cashout-mirakl-integration.git .
    $ mv /path/to/composer.phar .
    $ php composer.phar install


3. During the Composer installation (the last command), a prompt will ask you some answers
(thanks to incenteev/composer-parameter-handler library).
These answers will generate the `config/parameters.yml` file. This file contains all parameters need
for the application to function. Most of them are mandatory.
For more information, please go the parameters section.

4. Configure your web server so that HiPay can access the 'web/index.php'.
This configuration is beyond the scope of the present guide.

5. Note the URL from which the 'web/index.php' is accessible and contact HiPay’s Business IT Services
to configure your HiPay Wallet account.

6. Add the execution rights to the 'bin/console' file,
which is the entry point for the console functions of the application.
This is not mandatory, but advised to do so. Otherwise, you will have to use the PHP executable to run the console.

7. Run the following command:


    $ bin/console orm:schema-tool:update ––dump-sql ––force

This command will initialize the database with the correct tables.

8. To verify that your installation is correct, please go to the URL you sent to HiPay.
A white page with “Hello world” should be displayed.