## Example

The configuration section 'newUserDefaults' cannot be read because it is missing a section declaration:

          <configuration>
               <!-- HTTP Error 500.19 - Internal Server Error 
               The configuration section 'newUserDefaults' cannot 
               be read because it is missing a section declaration -->
               <newUserDefaults name="Custom1" />
          </configuration>

Must be supported by a _section definition_ and _handler_ class. The right configuration:

          <configuration>  
            <configSections>
              <section name="entityFramework" type="Internal.ConfigFile.EntityFrameworkSection />
              <section name="newUserDefaults" type="ConfigMvc.Configuration.NewUserDefaultsSection" />
            </configSections>

            <newUserDefaults city="Custom1" country="default" language="en" regionCode="1" />
            ...
          </configuration>

Handler class:

     namespace ConfigMvc.Configuration
     {
          public class NewUserDefaultsSection : ConfigurationSection
          {
               [ConfigurationProperty("city", IsRequired = true)]
               public string City
               {
                    get { return (string)this["city"]; }
                    set { this["city"] = value; }
               }

               [ConfigurationProperty("country", DefaultValue = "DefaultCountry")]
               public string Country
               {
                    get { return (string)this["country"]; }
                    set { this["country"] = value; }
               }

               [ConfigurationProperty("language")]
               public string Language
               {
                    get { return (string)this["language"]; }
                    set { this["language"] = value; }
               }

               [ConfigurationProperty("regionCode")]
               [IntegerValidator(MaxValue = 5, MinValue = 0)]
               public int RegionCode
               {
                    get { return (int)this["regionCode"]; }
                    set { this["regionCode"] = value; }
               }
          }
     }