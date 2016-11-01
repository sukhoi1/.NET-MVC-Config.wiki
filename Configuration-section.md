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
              <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection />
              <section name="newUserDefaults" type="ConfigMvc.Configuration.NewUserDefaultsSection" />
            </configSections>

            <newUserDefaults city="Custom1" country="default" language="en" regionCode="1" />
            ...
          </configuration>