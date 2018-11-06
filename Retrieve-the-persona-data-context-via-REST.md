### Data context

#### URL
GET /o/schizo/api/data-context

#### Goal
Returns the data context of the currently signed in user.

#### Response

```json
{
	"weather": {
		"temperature": 33
	} 
}
```

***

### Is persona

#### URL
GET /o/schizo/api/is-persona

#### Goal

Returns true if the currently signed in Liferay user is in fact a persona (matched by screen name). Returns false otherwise.

#### Response

```json
true
```

***

### Personas

#### URL
GET /o/schizo/api/personas

#### Goal

Returns a list of all personas defined in the system. Use this endpoint to e.g. create a custom Persona Sign In portlet.

#### Response

```json
[
	{
		"firstName": "Moses",
		"lastName": "The Lion",
		"screenName": "moses",
		"emailAddress": "moses@liferay.com",
		"portrait": "data:image/jpeg;base64,...",
		"bio": "Moses lives in the savannah, where it is extremely hot. Luckily, Moses doesn’t have to hunt for food himself. He delegates.",
		"loginUrl": "/c/portal/login?schizo=moses",
		"dataContext": {
			"weather": {
				"temperature": 33
			} 
		}
	},
	{
		"firstName": "Sakari",
		"lastName": "The Polar Bear",
		"screenName": "sakari",
		"emailAddress": "sakari@liferay.com",
		"portrait": "data:image/jpeg;base64,...",
		"bio": "Sakari lives on the North Pole, like all polar bears. Or was it the South Pole? Anyways, it is cold over there. Very cold.",
		"loginUrl": "/c/portal/login?schizo=sakari",
		"dataContext": {
			"weather": {
				"temperature": -25
			} 
		}
	}
]
```