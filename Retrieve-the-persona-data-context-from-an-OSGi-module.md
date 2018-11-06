### Set up dependency to Schizo.io

1. Install the Schizo library in your local Maven repository.
2. Use the following dependency information:
```xml
<dependency>
	<groupId>be.aca.coin.liferay</groupId>
	<artifactId>be.aca.coin.liferay.schizo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
</dependency>
```

### Reference Schizo in your own OSGi module

```java
@Component(
		immediate = true,
		service = WeatherService.class
)
public class PersonaWeatherService implements WeatherService {

	@Reference private Schizo schizo;

	public Weather getWeather(User user) {
		if (schizo.isPersona()) {
			JsonObject dataContext = new Gson().fromJson(schizo.getDataContext(), JsonObject.class);

			JsonObject weather = dataContext.getAsJsonObject("weather");

			if (weather != null) {
				float temperature = weather.get("temperature").getAsFloat();

				return new Weather(WeatherType.UNKNOWN, temperature);
			}
		}

		return null;
	}
}
```