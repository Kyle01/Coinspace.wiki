
# Schema #

## Users ##
Column Name     | Datatype    | Detail
-------------   |-------------| --------------------
ID              | Integer     | primary ID
username        | String      | not null, unique
password_digest | string      | not null

## Portfolio ##
Column Name     | Datatype    | Detail
-------------   |-------------| ---------------------
ID              | Integer     | primary ID
userId          | String      | foreign Id


## Positions ##
Column Name     | Datatype    | Detail
-------------   |-------------| ----------------
ID              | Integer     | primary ID
portfolioID     | String      | foreign Id
name            | String      | no null
Size            | float       | no null

## transactions ##
Column Name     | Datatype    | Detail
-------------   |-------------| ---------------------
ID              | Integer     | primary ID
portfolioID     | String      | foreign Id
name            | String      | not null
price           | float       | not null
size            | String      | not null
buy?            | boolean     | not null
timeStamps      | date        | not null

## Coins ##
Column Name      | Datatype          | Detail
-------------    |-------------      | ---------------------
ID               | Integer           | primary ID
name             | String            | not null
Price            | Price             | custom data type(float, date)
historical Price | array(of prices)  | no null


#### Notes ####
* User will have one portfolio
* Portfolio will belong to one user
* Portfolio will have many positions
* Portfolio will have many transactions
* Position will have one coin 
* Transactions will have one coin
