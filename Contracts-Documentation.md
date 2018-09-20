# Token contracts
## * DetailedERC20:
This contract is used to directly give the name,symbol and decimals for the token to avoid declarating the variables for it.
## * MintableToken:
This contract is used to provide mint(generate) tokens functionality to some specific address. It is generally used to increase the number of tokens available in the market. 
## * BurnableToken:
This contract is just the opposite of mintableToken. It is used to destroy the number of tokens to some specific address. Burnable amount of token is reflected in totalSupply of the token available in the market.
## * CappedToken:
This contract is used to give the limit/cap to amount of tokens to be mint. That means only X amount of tokens can be minted.
## * PausableToken:
This contract is used to pause/unpause the transfer, transferFrom functionality in token.
## * RBACMintable Token:
This contract is used to add mint functionality in the token also provide the way to add a user who can have mint priviledges to mint the tokens.
## * TokenTimeLock Token:
TokenTimelock is a token holder contract that will allow a beneficiary to extract the tokens after a given release time. That means user can only withdraw their tokens after the release time.
## * StandardBurnable Token:
This contract is similar to that of Burnable Token but adds the functionality of burn token from specified address.

***

# CrowdSale Contracts
## * Finalizable CrowdSale:
This contract is used to apply some our personal logic before initiating the crowdsale.
## * PostDelivery CrowdSale:
This contract is used to apply the provision that user will get the tokens after the end of the sale, not immediately the user sends the ETH to contract address.
## * Refundable CrowdSale:
This contract is used to apply the provision that user will get their ETH back if the funding goal is not reached.