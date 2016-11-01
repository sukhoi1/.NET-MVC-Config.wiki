### Example

**Note:** two connection strings with be displayed (one from Machine.config and one from local Web.config).

             /*
              * 2. Connection String
             **/

            var connectionStrings = WebConfigurationManager.ConnectionStrings;
            if (connectionStrings != null && connectionStrings.Count > 0)
            {
                var cs1 = connectionStrings[0];
                if (connectionStrings.Count == 2)
                {
                    var cs2 = connectionStrings[1];
                }
            }

            var y = WebConfigurationManager.AppSettings;

            // exception: The configuration is read only.
            //WebConfigurationManager.ConnectionStrings.Add(new ConnectionStringSettings()
            //{
            //    Name = "Sukhoi1",
            //    ConnectionString = "DemoConnectionString",
            //    ProviderName = "ProviderName"
            //});

            // exception: The configuration is read only.
            //WebConfigurationManager.ConnectionStrings.Clear();