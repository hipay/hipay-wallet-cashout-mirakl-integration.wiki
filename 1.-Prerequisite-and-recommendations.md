# General
- The `config/parameters.yml` file must be a YAML file with one top key named “parameters”.
A default example can be seen in the `config/parameters.yml.dist` file.
-The parameters.yml file should not be committed or transmitted to any third party.
- For more information about the inner workings, do not hesitate to see the repository of the library

# System
- You must have at least PHP 5.3.9. The library has dependencies who need PHP at least at this version.
- You should have and use composer. It is the best way to install the library or the integration.
- You should use MySQL. Even though the integration should function with most RDBMSs (thanks to Doctrine),
 it was only tested with MySQL 5.5.
- A web server is required, with a URL accessible by HiPay
with the HTTP verb POST so that server-to-server notifications can be sent by HiPay.
It can be Apache, Nginx or any other choice, as long as the other mandatory requirements are met.

# HiPay
- You must have a technical account before starting.
This is the wallet receiving all the money coming from the customer orders and subsequent payments.
- You must create the operator wallet beforehand.
You need a email who will not be used for another shop of the marketplace.
This email is should be the professional email of the marketplace operator.
For this you will need assistance from HiPay.
- A good understanding of APIs for cash-out transactions may be useful:
please refer to the HiPay Marketplace - APIs overview guide.
- Some operations require HiPay’s assistance: please contact HiPay’s
Business IT Services for technical support at [http://help.hipay.com](http://help.hipay.com).
- You have to provide the FTP. You have to give the connection information to HiPay for them to retrieve the documents

# Mirakl
- Even though Mirakl do not enforce the filling of the phone number, it must be completed to create a HiPay Wallet.
- Even though Mirakl only enforce the filling of the IBAN and the BIC in the banking information section, all form fields must be completed to add the banking information to HiPay.
- You should use only alphanumeric characters for the fields especially for banking information. This is an HiPay limitation as they only accept this category of characters.
- The version of the API should be at least 3. I cannot warrant the behavior for an earlier version.
- Should the API version be higher, as long as the concerned API called remain retro compatible, there should not be any problem.