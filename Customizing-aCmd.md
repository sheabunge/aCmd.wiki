To add additional settings to aCmd, create a file called `user.bat` (in the same directory an `aCmd.exe`), which will load on startup.

You could add these settings to `user.bat`:

	cd \
	color 0E
	title My Command Prompt
	cls

This would set the start directory to the root of the drive, change the color to yellow text on a white background, change the title to 'My Command Prompt' and remove the welcome message, respectively.

After checking in the current directory for `user.bat`, aCmd will then attempt to load `%APPDATA%\user.bat` if it exists. This is useful if you do not have the permissions to write to the directory where aCmd is stored.