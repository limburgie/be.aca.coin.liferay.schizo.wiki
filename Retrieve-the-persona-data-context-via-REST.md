### Get personas

#### URL
GET /o/schizo/api/personas

#### Goal

Returns a list of all personas defined in the system. Use this endpoint to e.g. create a custom Persona Sign In portlet.

#### Response

```
[
	{
		"firstName": "Moses",
		"lastName": "The Lion",
		"screenName": "moses",
		"emailAddress": "moses@liferay.com",
		"portrait": "data:image/jpeg;base64,...",
		"bio": "Moses lives in the savannah, where it is extremely hot. Luckily, Moses doesn’t have to hunt for food himself. He delegates.",
		"loginUrl": "/c/portal/login?schizo=moses",
		"dataContext": "{\n  \"weather\": {\n    \"temperature\": 33\n  }\n}"
	},
	...
]
```