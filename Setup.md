## Enable `FirefallFilter` for your requests

Objectify requires a filter to clean up any thread-local transaction contexts and pending asynchronous operations that remain at the end of a request.  Add this to your WEB-INF/web.xml:

```xml
<filter>
	<filter-name>FirefallFilter</filter-name>
	<filter-class>nz.co.delacour.firefall.core.FirefallFilter</filter-class>
</filter>
<filter-mapping>
	<filter-name>FirefallFilter</filter-name>
	<url-pattern>/*</url-pattern>
</filter-mapping>
```

If you are using something >= `Servlet API 3.0` (without `web.xml`), you can provide a WebFilter with the following code:
```java
import javax.servlet.annotation.WebFilter;
import nz.co.delacour.firefall.core.FirefallFilter;

@WebFilter(urlPatterns = {"/*"})
public class ObjectifyWebFilter extends FirefallFilter {}
```

### Guice Alternative

If you use Guice, you don't use web.xml to define filters.  Add this to your servlet module:

```java
filter("/*").through(FirefallFilter.class);
```

...and this to your business module:

```java
bind(FirefallFilter.class).in(Singleton.class);
```