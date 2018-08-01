`
###Schema

##Users 
| Column Name   | datayype    | Detail  |
| ------------- |:-------------:| -----:|
| ID      			  | Integer     | primary ID |
| username 				| String      |   not, null unique |
| password_digest | string      |    not null |
| portfolioID | integer      |    foreignID |


##Portfolio 
| Column Name   | datayype    | Detail  |
| ------------- |:-------------:| -----:|
| ID      			  | Integer     | primary ID |
| userId 				| String      |   foreignId |
| transactions | [date, coin, amount]   |    not null |
| positions |     				  |    not null |


##Coins 
| Column Name   | datayype    | Detail  |
| ------------- |:-------------:| -----:|
| ID      			  | Integer     | primary ID |
| Price 				| Price      |   custom data type |
| historical Price | array(of prices)      |  |

`