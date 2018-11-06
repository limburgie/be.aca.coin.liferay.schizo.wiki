### Access personas in the Control Panel

Once Schizo.io is [deployed](Install-Schizo.io) correctly, personas can be managed from the Control Panel of Liferay:

1. Sign in as an administrator.
2. Open the left side menu.
3. Open the Control Panel submenu.
4. Click on the Personas menu item (it is underneath Users and Organizations).

### Create a new persona

1. From the persona overview, click the plus icon in the right top of the screen.
2. Fill in the necessary fields. Required fields are screen name, email address, first name and last name, so at least provide a value for those fields.
3. Click the Save button at the bottom of the screen.

### Edit a persona

1. From the persona overview, click on a persona to open the Edit Persona screen.
2. Modify the appropriate fields.
3. Click the Save button at the bottom of the screen.

### Delete a persona

1. From the persona overview, click on a persona to open the Edit Persona screen.
2. Click the Delete button at the bottom of the screen.

### Persona properties

* **First name**: First name of the persona. Required.
* **Last name**: Last name of the persona. Required.
* **Screen name**: Screen name of the persona. Required. Should not be the screen name of an existing Liferay user.
* **Email address**: Email address of the persona. Required. Should not be the email address of an existing Liferay user.
* **Bio**: Short description of who the persona represents and what context it has. Optional.
* **Site memberships**: List of names of sites that the persona should be assigned to when he/she signs in. Each site name should be on a separate line, no commas or other delimiters. Optional.
* **Role assignments**: List of names of regular roles that the persona should be equipped with when he/she signs in. Each role name should be on a separate line, no commas or other delimiters. Optional.
* **Portrait**: Image that visualises the persona's portrait. Optional.
* **Persona data context**: JSON string that describes the data context of the persona. Should be valid JSON.