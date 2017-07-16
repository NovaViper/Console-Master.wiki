## Restart and Automatic Stop
Console Master has the ability to restart the server when the sever has closed. Also, Console Master can automatically

## Custom Arguments (RAM, Version, Jar, etc.)
You can set up custom arguments to the run script! (Ex: -o true nogui).

### RAM
You can also change the configurations with RAM allocation (Ex: -Xmx1G)

### Version
You can tell the console what Minecraft version your jar is created for (this helps identify what server you are using in case you are running more the one instance of Console Master)

### Jar
In case you ever mess up or change the name of your jar, you can tell the console the name of your jar

### Custom Location for Jar
Since v1.6.0, you now have the option to make Console Master search for your jar file inside in a folder where Console Master is **not** in (i.e. CM is in the Desktop folder, while a jar, named forge, is located within a folder on the Desktop folder called MyBigServer')

## Ngrok Support
The console can open Ngrok automatically, hence allowing for easy server setup and start each time! NOTE: You must have ngrok already installed and have it set in your PATH environment variable

## Factory Reset
In case you ever want to start completely new, Console Master offers an option to completely reset all user settings and prompt for set up once again!

## Powershell Gallery Check
Since v1.6.0, the script has been uploaded to Powershell Gallery! This allows for the script to now be able to check rather it is updated or not by simply using the PS command, `Update-Script`