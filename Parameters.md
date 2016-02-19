The following table describes the data in parameters.yml. Of course, the user you run the command with should have write access to all the paths you use in this file.

| Name                	        | Type    	                    | Required 	  | Default value 	| Description
|---------------------	        |:---------:                    |:----------: |---------------	|--------------------------------------------
| Mirakl
| `mirakl.frontKey`     	    |         	                    | ✓           |               	                                    | Mirakl API Shop key.Provided by Mirakl
| `mirakl.shopKey`      	    | String	                    | ✓        	  |               	                                    | Mirakl API Shop key.Provided by Mirakl
| `mirakl.operatorKey` 	        | String  	                    | ✓           |               	                                    | Mirakl API Operator key.Provided by Mirakl
| Mirakl cycles                 |       	                    |          	  |               	                                    |
| `cycle.days`                  | Array 	                    | ✓           |[1, 11, 21]                                          | Array of days (1 to 31) on which the cycles is run in the month
| `cycle.hour`                  | Integer	                    | ✓           |0               	                                    | Hour on which the cycle is run
| `cycle.minute`                | Integer	                    | ✓           |0               	                                    | Minute on which the cycle is run
| `cycle.interval.before`       | String	                    | ✓        	  |12 hours               	                            | Time to retire from the cycle time to form an interval from which we will fetch the transaction from Mirakl
| `cycle.interval.after`        | String	                    | ✓        	  |12 hours               	                            | Time to retire from the cycle time to form an interval from which we will fetch the transaction from Mirakl
| HiPay                         | 	                            |          	  |               	                                    |
| `hipay.wsLogin`               | String	                    | ✓           |               	                                    | HiPay web service login key for technical account
| `hipay.wsPassword`            | String	                    | ✓           |               	                                    | HiPay web service password key for technical account
| `hipay.baseUrl`               | String	                    | ✓           |               	                                    | Base URL to HiPay web service
| `hipay.entity`                | String	                    | ✓           |               	                                    | Provided by HiPay
| `hipay.locale`                | String	                    | ✓           |fr_FR               	                                | Locale of created accounts. Format should be: languageCode_ISO3166-1 alpha-2 country code
| `hipay.timezone`              | String	                    | ✓           |Europe/Paris               	                        | Time zone of created accounts. Please see [the php manual](http://php.net/manual/en/timezones.php) for a list of time zones
| `hipay.merchantGroupId`       | Integer	                    | ✗           |               	                                    | Provided by HiPay
| HiPay accounts                | 	                            |          	  |               	                                    |
| `account.technical.email`     | String	                    | ✓           |               	                                    | Technical HiPay Wallet  account email
| `account.technical.hipayId`   | Integer	                    | ✓           |               	                                    | Technical HiPay Wallet  ID
| `account.operator.email`      | String	                    | ✓           |               	                                    | Operator  HiPay Wallet  email
| `account.operator.hipayId`    | Integer	                    | ✓           |               	                                    | Operator  HiPay wallet  ID
| HiPay labels
| `label.public`                | String	                    | ✓           |Public {{miraklId}} – {{hipayId}} - {{cycleDate}}    | Public label for HiPay transfers. Please see hereafter for more details.
| `label.private`               | String	                    | ✓           |Private {{miraklId}} – {{hipayId}} - {{cycleDate}}   | Private label for HiPay transfers. Please see hereafter for more details.
| `label.withdraw`              | String	                    | ✓           |Withdraw {{miraklId}} – {{hipayId}} - {{cycleDate}}  | Withdrawal label for HiPay withdraw. Please see hereafter for more details.
| FTP
| `ftp.host`                    | String	                    | ✓           |               	                                    | FTP hostname
| `ftp.username`                | String	                    | ✓           |               	                                    | FTP username
| `ftp.password`                | String	                    | ✓           |               	                                    | FTP password
| `ftp.port`                    | Integer	                    | ✓           |21               	                                | FTP port
| `ftp.connectionType`          | String	                    | ✓           |ftp               	                                | FTP connection type. Expects ftp, sftp, ftps or local
| `ftp.timeout`                 | Integer	                    | ✓           |90               	                                | FTP timeout
| `ftp.passive`                 | Boolean	                    | ✓           |false               	                                | Enables FTP passive mode
| Database
| `db.driver`                   | String	                    | ✓           |pdo_mysql               	                            | PHP PDO driver. Please refer to [the php manual](http://php.net/manual/en/pdo.drivers.php) for a list of PDO drivers
| `db.host`                     | String	                    | ✓           |               	                                    | DB hostname
| `db.username`                 | String	                    | ✓           |               	                                    | DB username
| `db.password`                 | String	                    | ✓           |               	                                    | DB password
| `db.name`                     | String	                    | ✓           |               	                                    | DB name
| `db.port`                     | Integer	                    | ✓           |               	                                    | DB port
| Mail
| `mail.host`                   | String	                    | ✓           |               	                                    | SMTP server hostname
| `mail.port`                   | Integer	                    | ✓           |               	                                    | SMTP server port
| `mail.security`               | String	                    | ✓           |               	                                    | SMTP server security
| `mail.username`               | String	                    | ✓           |               	                                    | SMTP server username
| `mail.password`               | String	                    | ✓           |               	                                    | SMTP server password
| `mail.subject`                | String	                    | ✓           |               	                                    | Mail subject
| `mail.to`                     | String or Array of string	    | ✓           |               	                                    | Mail recipients for various notifications (notably error notifications)
| `mail.from`                   | String or Array of string	    | ✓           |               	                                    | Mail senders
| Miscellaneous
| `debug`                       | Boolean	                    | ✓           |false               	                                | Activates Debug mode
| `default.zip.path`            | String	                    | ✓           |/tmp/documents.zip               	                | Default path to save the downloaded zip file
| `default.ftp.path`            | String	                    | ✓           |/               	                                    | Default path to the folder containing the shops’ documents on the remote server
| `log.file.path`               | String	                    | ✓           |/var/log/hipay.log               	                | Path to the log file

Labels give a description of the transaction (transfer or withdraw) and appear on the account statement.
For label parameters (label.public, label.private, label.withdraw), the following placeholder strings can be used, which will be replaced before sending the data to HiPay.
Each string must be surrounded by {{ and }} to be replaced.

| Placeholder     | Description                                                             |
|-----------------|-------------------------------------------------------------------------|
| `miraklId`      | Shop ID if it exists, or operator ID in case of an operator’s operation |
| `amount`        | Amount of the operation                                                 |
| `hipayId`       | HiPay Wallet account ID                                                 |
| `cycleDate`     | Cycle date of the operation                                             |
| `cycleDateTime` | Cycle date and time of the operation                                    |
| `cycleTime`     | Cycle time of the operation                                             |
| `date`          | Execution date of the operation                                         |
| `dateTime`      | Execution date and time of the operation                                |
| `time`          | Execution time of the operation                                         |


