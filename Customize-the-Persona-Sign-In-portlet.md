The Persona Sign In portlet can be customized using an [Application Display Template](https://dev.liferay.com/en/develop/tutorials/-/knowledge_base/7-0/application-display-templates) (ADT).

### Creating an ADT for the portlet

1. Sign in as an administrator.
2. Open the left side menu.
3. Under the site, select Build > Application Display Templates.
4. Click the Plus (+) in the upper right corner and select "Persona Sign In Template".
5. Write the desired ADT (use the default as a starting point).

### Example: use information from the persona's data context inside the ADT

```html
<#if themeDisplay.signedIn>
	<p>You are signed in as <#if schizo.persona>persona<#else>real user</#if> <a href="${themeDisplay.URLMyAccount}">${themeDisplay.user.fullName}</a>.</p>
	<a class="btn btn-default" href="${themeDisplay.URLSignOut}">Sign out</a>
<#else>
	<#list schizo.personas>
		<div class="row">
			<#items as persona>
				<#assign temperature = jsonFactoryUtil.createJSONObject(persona.dataContext).getJSONObject("weather").getInt("temperature")> 
				<div class="col-md-2 text-center">
					<div class="card">
						<a href="${persona.loginUrl}">
							<#if persona.portrait??>
								<img src="${persona.portrait}" width="100%"/>
							<#else>
								<img src="/image/user_male_portrait" width="100%"/>
							</#if>
						</a>
						<div class="card-row card-row-padded card-row-valign-top">
							<div class="card-col-content">
								<h3 class="text-center">
									<a href="${persona.loginUrl}">${persona.firstName} (${temperature}&deg;C)</a>
								</h3>
								<p class="lfr-card-subtitle-text">${persona.bio}</p>
							</div>
						</div>
					</div>
				</div>
			</#items>
		</div>
	<#else>
		<p>No personas were defined.</p>
	</#list>
</#if>
```

### Configure the ADT inside the Sign In Portlet

1. Open the Configuration screen for the portlet.
2. Select the desired ADT.
3. Click the Save button.
4. Close the Configuration screen and refresh the page.