### POST order-info
### Permission
**Trade APIs are private. When using trade APIs, you need to API ID and Secret has trade permission.**

### Parameters
 
parameter	type	mandatory	value(s)	remarks	   
api_key	string	true			   
order_id	string	true			   
type	string	true			   
secret	string	true			 
Response
 
name	type	mandatory	value(s)	remarks	   
status	string	true	ok, error		   
timestamp	long	true			   
orders	object	true			   
order	type	mandatory	value(s)	remarks	   
id	string	true			   
date
	string	true			   
price
	decimal	true			   
total_fee
	decimal	true			   
filled_quantity
	decimal	true
			 
**Please be noted that parameter names are case sensitive.**
**Response Sample**
### POST order-info

<pre>
<code>
{
	"status":"ok",
	"timestamp":1537883934304,
	"orders":[
		{
			"date":1533820052000,
			"id":12,
			"price":15,
			"total_fee":0,
			"filled_quantity":1	
		}
	]
}
</code>
</pre>