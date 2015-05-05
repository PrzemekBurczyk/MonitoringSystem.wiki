Komunikacja bibliotek z serwerm:
* 4 byte header TCP
* na razie używamy jsona

* format wiadomości oznaczającej co udostępnianie:
	{
		devideName: <string>, 
		sensors: [
			{
				id: <itneger>, 
				name: <string>, 
				description: <string>, 
				type: ("integer" | "string")
			} * 
		]
	}
* format wiadomosci z żadaniem przesyłania:
	{
		sensorsToUpdate: {
			<sensor_id> : <boolean - turn on / turn off>,
			<sensor_id> : <boolean - turn on / turn off> ....
	}

* format wiadomości z danymi:
	{
		sensors: {
			<sensor_id> : {
				value: <value>, 
				timestamp: <timestamp>
			} *
		}
	}
		 
