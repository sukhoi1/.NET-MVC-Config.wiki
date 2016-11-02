## Example

Implementation:
* ConfigurationSectionGroup
* ConfigurationSection
* ConfigurationElementCollection
* ConfigurationElement

Validation

1. Section;
2. Section with attributes;
3. Section with collection of default (add/remove/clear) elements;
4. Section with renamed collection elements;
5. Section with nested collections;
6. Group + above;

## Nested Collections

http://stackoverflow.com/questions/5661544/correct-implementation-of-a-custom-config-section-with-nested-collections

	<configuration>
		<configSections>
			<sectionGroup name="MyCustomer">
				<section name="CatalogMappings" type="MyCustom.MyConfigSection" />
			</sectionGroup>
		</configSections>
		<MyCustomer>
			<catalogMappings>
				<catalog name="toto">
					<mapping value="1" displayText="titi" />
					<mapping value="2" displayText="tata" />
				</catalog>
				<catalog name="toto2">
					<mapping value="1" displayText="titi2" />
					<mapping value="2" displayText="tata2" />
				</catalog>
			</catalogMappings>
		</MyCustomer>
	</configuration>