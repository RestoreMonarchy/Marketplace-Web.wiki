### Default configuration
```xml
<?xml version="1.0" encoding="utf-8"?>
<MarketplaceConfiguration xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <ApiUrl>https://localhost:5001/api</ApiUrl>
  <ApiKey>f215ab5d-e761-415e-b2de-f97db5069977</ApiKey>
  <WebSocketUrl>ws://localhost:5001/ws</WebSocketUrl>
  <ServerId>0</ServerId>
  <WebSocketsReconnectDelayMiliseconds>5000</WebSocketsReconnectDelayMiliseconds>
  <ProductsRefreshMiliseconds>60000</ProductsRefreshMiliseconds>
  <TimeoutMiliseconds>3000</TimeoutMiliseconds>
  <MessageColor>yellow</MessageColor>
  <Debug>true</Debug>
</MarketplaceConfiguration>
```
**Configuration options:**
* `ApiUrl` - Url to Web API of your Marketplace Web
* `ApiKey` - Web API access key, global admin has it in dashboard
* `WebSocketsUrl` - Url to the websockets server
* `ProductRerfreshMiliseconds` - The refresh time of fetching last purchased products for the server from Marketplace-Web
* `TimeoutMiliseconds` - The timeout time of all MarketplacePlugin web requests
* `MessageColor` - The default color of all MarketPlugin translation messages
* `Debug` - If enabled it displays more log message in console
### Default translations
```xml
<?xml version="1.0" encoding="utf-8"?>
<Translations xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <Translation Id="ClaimInvalid" Value="Invalid usage. Use: /claim ID" />
  <Translation Id="ClaimAlready" Value="You have already claimed this order or it's not yours!" />
  <Translation Id="ClaimSuccess" Value="Successfully claimed your {0} of order {1}!" />
  <Translation Id="SellInvalid" Value="Invalid usage. Use: /sell price" />
  <Translation Id="SellSuccess" Value="Successfully put your {0} on sale for {1}!" />
  <Translation Id="SellTimeout" Value="Timeout, Try again later. {0} returned" />
  <Translation Id="SellLimit" Value="You have reached the limit of maximum active sellings. {0} returned" />
</Translations>
```
### Commands
* `/sell <price>` - Opens a vault like storage, where player has to drag and drop one item, which then goes on sale for specified `<price>`.
* `/claim <id>` - Claims the market item with specified `<id>` if player got it bought and not claimed earlier.
### Permissions
`sell`, `claim`