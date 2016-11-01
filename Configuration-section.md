## Example

The configuration section 'newUserDefaults' cannot be read because it is missing a section declaration:

          <configuration>
               <!-- HTTP Error 500.19 - Internal Server Error 
               The configuration section 'newUserDefaults' cannot 
               be read because it is missing a section declaration -->
               <newUserDefaults name="Custom1" />
          </configuration>

Must be supported by a _section definition_ and _handler_ class.