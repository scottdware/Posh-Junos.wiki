### `Invoke-JunosConfig`

This function allows you to configure multiple Junos devices using a template-style format. The command takes two mandatory arguments, and one optional one:

**Mandatory**
- `ConfigFile`
    - This is the text file that has all of your commands that you wish to deploy.

- `DeviceCSV`
    - This is the .CSV file that has all of your devices, credentials, and configurable items that will be referenced in the configuration file.

**Optional**
- `LogFile`
    - If you have this option specified, all of the results will be logged to a file that you specify.

#### Config File Format


#### CSV File Format