> Lab-project: https://github.com/sukhoi1/.NET-MVC/wiki/2.-Configuration

# Terminology

* Configuration sections - XML elements that have one or more elements;
* Configuration groups - elements that have one or more "configuration sections";
* WebConfigurationManager class;
* The data (connection strings) you are presented with is merged from the set of files (machine.config, etc.);
* How do I resolve “HTTP Error 500.19 - Internal Server Error” on IIS7.0 : http://stackoverflow.com/questions/929131/how-do-i-resolve-http-error-500-19-internal-server-error-on-iis7-0



## configuration files in asp.net | web.config | configuration
https://www.youtube.com/watch?v=0s4u5Camy_E

## Why are application settings read-only in app.config?

WebConfigurationManager.AppSettings.Add("MyCustomWebConfigSetting", "test"); // exception

http://stackoverflow.com/questions/758389/why-are-application-settings-read-only-in-app-config