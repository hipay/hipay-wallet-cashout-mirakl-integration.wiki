# General usage

The HiPay Wallet cash-out integration for Mirakl is intended to be used with a *cron*, but can be used directly from the command line. In facts, this software is supposed to execute tasks automatically, which is why you need to configure *cron* jobs (or any other alternative) that will exectute commands at the appropriate time automatically.

Please note that default values for command line arguments/parameters are defined in the `parameters.yml`.

There are 3 main commands that need to be run automatically by relying on *cron* jobs:

- [Vendor processing](#vendor-processing)
- [Cash-out generation](#cash-out-generation)
- [Cash-out processing](#cash-out-processing)

There are also two debug commands that do not need to be run using a *cron* job:

- [Listing Wallet accounts](#listing-wallet-accounts)
- [Getting bank information](#getting-bank-information)

# Notifications

In some cases, the HiPay Wallet integration for Mirakl can encounter errors or issues that cannot be managed automatically. In such a case, a notification is sent by e-mail in order to inform you about the issue. The recipent of the e-mail can be configured in the `parameters.yml` file. When this documentation refers to a "notification" being sent upon error, that means an e-mail notification.

# Available commands

## Vendor processing

### Command call

	$ php bin/console vendor:process

### Execution
1. Retrieves the vendors from Mirakl.
2. Saves the vendors: creates the HiPay Wallet account, if not already created, or gets the HiPay Wallet account number from HiPay.
3. Validates them.
4. Transfers the KYC files from Mirakl to the FTP server set in the configuration.
There is no check for the presence of the files before the transfer, if a file already exists on the FTP server with the same name, it will be erased.
Therefore, you should empty this FTP every now and then. If there is a problem, the command will halt its execution.
5. Adds the bank information on the HiPay Wallet account if not already done or checks HiPay’s bank information against the data from Mirakl to make sure they match.
If these are not the same, an error notification is sent.

### Arguments
|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|lastUpdate |Date |No         |Date of the last update of Mirakl shops

### Options

|Name       |Type     | Description                           |
|-----------|---------|---------------------------------------|
|zipPath    |String   |Path where the zip containing the documents should be saved
|ftpPath    |String   |Path on the FTP where the KYC files should be transferred

### Cron example
Below is an example of how your cron job may be configured. Replace `path/to/bin/console` by the proper path to the `console` file.
This command should be run as often as the vendors update their data. 

	0 0 */7 * * php path/to/bin/console vendor:process `date +%Y-%m-%d`

## Cash-out generation

### Command call

	$ php bin/console cashout:generate

### Execution
1. Retrieves the *PAYMENT* transactions from Mirakl to get all the payment vouchers of the cycle.
2. Calculates the amount due to the vendors and the operator thanks to the retrieved payment vouchers.
3. Creates the operations to be executed afterwards, validate them and saves them.

### Arguments

|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|cycleDate  |Date |No         |Sets the cycle date                    |

### Options

|Name               |Type       | Description                           |
|-----------        |---------  |---------------------------------------|
|executionDate      |String     |Date to consider for cycle date computing
|intervalBefore     |Interval   |Interval to subtract from cycleDate
|intervalAfter      |Interval   |Interval to add to cycleDate

### Cron exemple

Below is an example of how your cron job may be configured. Replace `path/to/bin/console` by the proper path to the `console` file.
This command should be run right after the payment cycle was made in Mirakl.

	30 0 1,11,21 * * php path/to/bin/console cashout:generate `date +%Y-%m-%d`

## Cash-out processing

### Command call

	$ php bin/console cashout:process

### Execution
1. Executes, on the HiPay Wallet platform, the transfer of operations in statuses *CREATED* and *TRANSFER_FAILED* dating from at least one day.
2. Executes, on the HiPay Wallet platform, the withdrawal of operations in statuses *TRANSFER_SUCCESS* and *WITHDRAW_FAILED* dating from at least one day.

### Arguments
This command doesn’t have any argument.

### Options
This command doesn’t have any option.

### Cron exemple

Below is an example of how your *cron* job may be configured. Replace `path/to/bin/console` by the proper path to the `console` file.
This command should be run when you have payments you want to transfer to your sellers. Basically, after the `cashout:generate` command completes.

	30 2 1,11,21 * * path/to/bin/console cashout:process `date +%Y-%m-%d`

## Listing Wallet accounts

### Command call

	$ php bin/console vendor:wallet:list

### Execution
1. Retrieves the HiPay Wallet account information associated with a merchant group id (associated with an entity)
2. Displays them in a table

### Arguments

|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|merchantGroupId  |Integer | No       |A merchant group id for fetching the wallets                   |

### Options

This command doesn’t have any option.


## Getting bank information

### Execution
1. Retrives the bank information status for a specific HiPay Wallet account ID
2. If that status is validated, display the information stored by HiPay

### Argument
|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|hipayId  |Integer | Yes      |The wallet id from which we fetch the bank information              |

### Option
This command doesn’t have any option.
