### POST open-orders
### Permission
**Trade APIs are private. When using trade APIs, you need API ID and Secret has trade permission.**
**Parameters**

parameter	type	mandatory	value(s)	remarks	   
api_key	string	true			   
symbol	string	true			   
secret	string	true			 
Response
 
name	type	mandatory	value(s)	remarks	   
status	string	true	ok, error		   
timestamp	long	true			   
orders	object	true			   
orders	type	mandatory	value(s)	remarks	   
timestamp	string	true			   
currency	string	true			   
type	string	true			   
price	decimal	true			   
units_filled	decimal	true			   
units_total	decimal	true			   
estimated_total	decimal	true	
		 
**Please be noted that parameter names are case sensitive.**
**Response Sample**
**POST open-orders**

<pre>
<code>
{
"status":"ok",
"orders":[
{
"timestamp":1537876616000,
"type":"BUY",
"price":0.0001,
"currency":"BTC",
"units_filled":"5.00000000",
"units_total":"10.00000000",
"estimated_total":"0.00050000"
},
{
"timestamp":1537880675000,
"type":"BUY",
"price":0.0001,
"currency":"BTC",
"units_filled":"0.00000000",
"units_total":"10.00000000",
"estimated_total":"0.00100000"
},
{
"timestamp":1537882992000,
"type":"BUY",
"price":0.001,
"currency":"BTC",
"units_filled":"0.00000000",
"units_total":"1.00000000",
"estimated_total":"0.00100000"
}
],
"timestamp":1537883201960
} 
</pre>
</code>
