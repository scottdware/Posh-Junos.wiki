### `Invoke-JunosConfig`

This function allows you to configure multiple Junos devices using a template-style format. The command takes two mandatory arguments, and one optional one:

**Mandatory**
- `ConfigFile`
    - This is the text file that has all of your commands that you wish to deploy.

- `DeviceCSV`
    - This is the .CSV file that has all of your devices, credentials, and configurable items that will be referenced in the configuration file.

**Optional**
- `LogFile`
    - If you have this option specified, all of the results will be logged to a file that you specify. Please note that if you are configuring a lot of devices, and you don't log to a file, your console can get filled up quite a bit.

#### Config File Format

All of the commands must be in `set` format, and the custom value that you want to configure must be referenced by using the following format:

`{<number>}`

This variable will be referenced in the .CSV file (see the section below for details) that will hold our configuration for that item. The number **_must_** start at 0, and can continue for as many items as you wish to configure.

For example, say we want to configure logging on a few devices, but each of them will be sourced from a different IP address. We create a configuration file that looks like the following:

```
set system syslog source-address {0}
set system syslog host 1.1.1.1 port 514
```

Now we move ahead to the .CSV file, and how we reference this value.

#### CSV File Format

First off, you **_must_** have a header row in your .CSV file, as it will help determine what items you want to configure. The format is typical of any .CSV file, except for the fact that the **_first three columns_** must be `device, user, password`.

![](https://raw.githubusercontent.com/scottdware/images/master/csv1.jpg)

- All subsequent column names must **_NOT_** contain the following characters: `- _ <space>`. I recommend using "camelCase" style naming.
- If you have values that contain a space, such as an interface description...please enclose them in double-quotes `""`.

After these three columns, then you can place any other configurable items you wish. If you remember back in our example configuration file, our first variable started with `{0}`. This number references the first column that you can use to store your configurable items. So basically it's the 4th column, as the first three are reserved.

For example, you are configuring a source IP address for logging, so you could name your column `sourceIP` and your .CSV file would look like the following:

![](https://raw.githubusercontent.com/scottdware/images/master/csv2.jpg)

If you have a lot more items, then in your configuration file just be sure to match the columns in sequential order. So `{1}` would be column 5 (E), `{2}` would be column 6 (F), etc.

#### Log File

If you specified sending your logs to a file, then the file will look like something similar to this:

```
[03/28/2014 10:05:07] Starting configuration on firewall-1.company.com...
[03/28/2014 10:05:08] ERROR: Couldn't establish a connection to firewall-1.company.com.
[03/28/2014 10:05:08] Please verify your credentials, and that the device is reachable.
[03/28/2014 10:05:22] Starting configuration on 192.168.1.254...
warning: Clustering enabled; using private edit
warning: uncommitted changes will be discarded on exit
Entering configuration mode
node0: 
configuration check succeeds
node1: 
commit complete
node0: 
commit complete
Exiting configuration mode

[03/28/2014 10:06:31] Closing connection to 192.168.1.254.
```

#### Screenshots

![](https://raw.githubusercontent.com/scottdware/images/master/console1.jpg)

![](https://raw.githubusercontent.com/scottdware/images/master/console2.jpg)

### `Invoke-RpcCommand`

This function allows you to execute commands on a given Junos device. The command takes the following arguments:

**Mandatory**
- `Device`
    - The Junos device you wish to execute the command on.

- `Command`
    - The command that you want to execute. Please enclose in double quotes "".

- `User`
    - The username you want to execute the command as.

**Optional**
- `Password`
    - The password for the username specified. If you omit this, you will be prompted for the password instead (more secure).

- `File`
    - This will allow you to save your results to the given file.

#### Examples

`Invoke-RpcCommand -Device firewall-1.company.com -User admin -Command "show chassis routing-engine"`

Will prompt you for a password, and display the following:

```
Password: ********
node0:
--------------------------------------------------------------------------
Routing Engine status:
    Temperature                 49 degrees C / 120 degrees F
    CPU temperature             47 degrees C / 116 degrees F
    Total memory              2048 MB Max  1249 MB used ( 61 percent)
      Control plane memory    1088 MB Max   598 MB used ( 55 percent)
      Data plane memory        960 MB Max   653 MB used ( 68 percent)
    CPU utilization:
      User                       9 percent
      Background                 0 percent
      Kernel                    10 percent
      Interrupt                  0 percent
      Idle                      81 percent
    Model                          RE-SRX240H2
    Serial ID                      AAFR9319
    Start time                     2014-03-26 04:20:16 EDT
    Uptime                         5 days, 5 hours, 19 minutes, 17 seconds
    Last reboot reason             Router rebooted after a normal shutdown.
    Load averages:                 1 minute   5 minute  15 minute
                                       0.44       0.40       0.37

node1:
--------------------------------------------------------------------------
Routing Engine status:
    Temperature                 46 degrees C / 114 degrees F
    CPU temperature             44 degrees C / 111 degrees F
    Total memory              2048 MB Max  1106 MB used ( 54 percent)
      Control plane memory    1088 MB Max   457 MB used ( 42 percent)
      Data plane memory        960 MB Max   653 MB used ( 68 percent)
    CPU utilization:
      User                       5 percent
      Background                 0 percent
      Kernel                     4 percent
      Interrupt                  0 percent
      Idle                      91 percent
    Model                          RE-SRX240H2
    Serial ID                      AAFR9312
    Start time                     2014-03-26 10:14:45 EDT
    Uptime                         4 days, 23 hours, 24 minutes, 48 seconds
    Last reboot reason             Router rebooted after a normal shutdown.
    Load averages:                 1 minute   5 minute  15 minute
                                       0.07       0.04       0.04
```