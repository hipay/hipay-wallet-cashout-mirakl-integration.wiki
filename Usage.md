his program is intended to be used with a cron, but can be used directly from the command line.
Please note that default values for command line arguments/parameters are defined in the parameters.yml.

There are 3 main commands:

## Vendor processing


    $ bin/console vendor:process


### Execution
1. Retrieves the vendors from Mirakl.
2. Saves the vendors: creates the HiPay Wallet account, if not already created, or gets the HiPay Wallet account number from HiPay.
3. Validates them.
4. Transfers the KYC files from Mirakl to the FTP set in the configuration.
There is no check for the presence of the files before the transfer, if a file already exist in the ftp with the same name, it will be erased.
Therefore, you should empty this FTP every now and then. If there is a problem, the command will halt its execution.
5. Adds the bank information on the HiPay Wallet account if not already done or checks HiPay’s bank information against the data from Mirakl to make sure they match.
If these are not the same, an error notification is sent.

### Argument
|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|lastUpdate |Date |✗         |Date of the last update of Mirakl shops

### Option

|Name       |Type     | Description                           |
|-----------|---------|---------------------------------------|
|zipPath    |String   |Path where the zip containing the documents should be saved
|ftpPath    |String   |Path on the FTP where the KYC files should be transferred

### Cron exemple
This command should be played often (as often as the vendor update their data)

0 0 */7 * * path/to/bin/console vendor:process \`date +%Y-%m-%d\`

## Cashout generate


    $ bin/console cashout:generate


Functions:
1. Retrieves “PAYMENT” transactions from Mirakl to get all the payment vouchers of the cycle.
2. Calculates the amount due to the vendors and the operator thanks to the retrieved payment vouchers.
3. Creates the operations to be executed afterwards, validate them and saves them.

### Argument
|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|cycleDate  |Date |✗         |Sets the cycle date                    |

### Option

|Name               |Type       | Description                           |
|-----------        |---------  |---------------------------------------|
|executionDate      |String     |Date to consider for cycle date computing
|intervalBefore     |Interval   |Interval to remove from cycleDate
|intervalAfter      |Interval   |Interval to add to cycleDate

### Cron exemple

This command should be run right after the payment cycle was made at Mirakl

30 0 1,11,21 * * path/to/bin/console vendor:process \`date +%Y-%m-%d\`

## Cashout process


    $ bin/console cashout:process


### Execution
1. Executes, on the HiPay Wallet platform, the transfer of operations in statuses “CREATED” and “TRANSFER_FAILED” dating from at least one day.
2. Executes, on the HiPay Wallet platform, the withdrawal of operations in statuses “TRANSFER_SUCCESS” and “WITHDRAW_FAILED” dating from at least one day.

### Argument
This command doesn’t have any argument.

### Option
This command doesn’t have any option.

### Cron exemple

This command should be run as soon as possible (when you have payments you want to transfer to your sellers)

30 2 1,11,21 * * path/to/bin/console vendor:process \`date +%Y-%m-%d\`

The following commands are not included in the full cashout process but may be useful for debugging :
You need to have debug at true to see something

## Wallet list


    $ bin/console vendor:wallet:list


### Execution
1. Retrieve from HiPay the wallet associated with a merchant group id (associated with an entity)
2. Display them in a table


### Argument
|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|merchantGroupId  |Integer |✗         |a merchant group id for fetching the wallets                   |

### Option
This command doesn’t have any option.


## Bank information

### Execution
1. Retrive from HiPay the bank information status
2. If that status is validated, display the information stored by HiPay

### Argument
|Name       |Type | Required | Description                           |
|-----------|-----|----------|---------------------------------------|
|hipayId  |Integer |✓         |The wallet id from which we fetch the bank information              |

### Option
This command doesn’t have any option.