### Export persona definitions

Persona definitions can be exported from Liferay's System Settings:

1. Sign in as administrator.
2. Open the left side menu.
3. Select Control Panel > Configuration > System Settings.
4. Open the Third Party configuration category.
5. Select the Schizo configuration item from the left.
6. Open the menu in the upper right corner of the screen and select Export.
7. Save the file to your local system.

### Import persona definitions

The configuration export file can be moved under <liferay.home>/osgi/configs to initialise persona definitions on a clean environment.

This way, persona definitions can be:
* Shared with other team members.
* Deployed to and synchronised across different environments (DEV-TST-UAT-PRD).
* Stored in a version control system.