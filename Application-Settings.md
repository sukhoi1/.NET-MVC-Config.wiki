## Example

Web.config

            <appSettings>
                <add key="webpages:Version" value="3.0.0.0" />
                <add key="webpages:Enabled" value="false" />
                <add key="ClientValidationEnabled" value="true" />
                <add key="UnobtrusiveJavaScriptEnabled" value="true" />
                <add key="defaultLanguage" value="C#" />
                <add key="numeric" value="3" />
            </appSettings>

Using WebConfigurationManager:

            /* 
             * 1. Application Settings
            **/

            // reading app settings by index
            var index0 = WebConfigurationManager.AppSettings[0];
            var index1 = WebConfigurationManager.AppSettings[1];

            // reading app settings by key
            var y1 = WebConfigurationManager.AppSettings["ClientValidationEnabled"];
            var y2 = WebConfigurationManager.AppSettings["webpages:Enabled"];
            var y3 = WebConfigurationManager.AppSettings["unknown"];

            var keys = WebConfigurationManager.AppSettings.AllKeys;

            // the following lines return keys only, but no values
            var a1 = WebConfigurationManager.GetWebApplicationSection("appSettings");
            var a2 = WebConfigurationManager.GetWebApplicationSection("runtime");
            var a3 = WebConfigurationManager.GetWebApplicationSection("system.web");
            var a4 = WebConfigurationManager.GetWebApplicationSection("runtime");

            // exception: can not cast object to string
            // string displaySetting = a4;

            // exception: The configuration is read only.
            // WebConfigurationManager.AppSettings.Add("MyCustomWebConfigSetting", "test");
            // WebConfigurationManager.AppSettings.Add("TestRemove", "B");
            // WebConfigurationManager.AppSettings.Remove("TestRemove");
