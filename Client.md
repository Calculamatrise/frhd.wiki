The main hub for interacting with the Free Rider HD API, and the starting point for any bot.

**extends** [BaseClient](https://github.com/Calculamatrise/frhd/wiki/BaseClient)

## Properties
### .user
User that the client is logged in as

**Type: ?[User](https://github.com/Calculamatrise/frhd/wiki/User)**

## Methods
### .communitySignup(username, email, [callback])
Creates a user account in the Free Rider HD Community forums.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .communityTransfer(username, email, secondary, [callback])
Transfer a community account to a secondary email address.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**


### .generateCoupon(platform, coins, gems, [callback])
Generate a coupon code.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .redeemCoupon(code, [callback])
Redeem a coupon code.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**