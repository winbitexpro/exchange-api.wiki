## Authentications
Exchange API has two types of authentication, market and trade.
## Market API
Users can get latest market data via market APIs. Market APIs are public.
 
<table>
<thead>
		<tr>
			<th align="left">Features</th>
			<th align="left">API</th>
			<th align="left">Details</th>
		</tr>
		<tr>
			<td>Get Latest Price (Ticker)</td>
			<td>GET get-ticker</td>
			<td>Details</td>
		</tr>
		<tr>
			<td>Get Orderbook</td>
			<td>GET get-order-book</td>
			<td>Details</td>
		</tr>
		<tr>
			<td>Get Symbol</td>
			<td>GET get-symbol</td>
			<td>Details</td>
		</tr>
		<tr>
			<td>Get Latest Trade Records</td>
			<td>GET get-trade</td>
			<td>Details</td>
		</tr>
</thead>
</table>


Trade API
Users can trade via trade APIs in Exchange. Trade APIs are private. When using trade APIs, you need to sign according to API ID and Secret with trade permission.
 
Features	API	Details	   
Get Account Balance	POST get-balance	Details	   
Place Order	POST create-order	Details	   
Check Order Status	POST order-info	Details	   
Cancel Order	POST cancel-order	Details	   
Check Open Orders	POST open-orders	Details	 

