The [Schizo interface](Retrieve-the-persona-data-context-from-an-OSGi-module#the-schizo-interface) is automatically exposed as a template variable in all journal and theme templates.

This way you can e.g.:
* embed the list of persona's in your theme's portal_normal.ftl
* embed the list of persona's inside a web content article on the homepage
* ...

Check out the [default Application Display Template](https://github.com/limburgie/be.aca.coin.liferay.schizo/blob/develop/src/main/resources/be/aca/coin/liferay/schizo/internal/signin/adt/default.ftl) in the source code for an example how to access and use the injected `${schizo}` variable.