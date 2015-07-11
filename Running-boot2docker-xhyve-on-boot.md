To launch boot2docker-xhyve on boot on OS X, create a file `/Library/LaunchDaemons/boot2docker.xhyve.plist` and with following content. Replace `$PATH2BOOT2DOCKERXHYVE` with the path to the boot2docker-xhyve repository, and make sure PATH includes where you've placed `xhyve`.

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
    	<key>Label</key>
    	<string>boot2docker.xhyve</string>
    	<key>WorkingDirectory</key>
    	<string>$PATH2BOOT2DOCKERXHYVE</string>
    	<key>ProgramArguments</key>
    	<array>
    		<string>./xhyverun.sh</string>
    	</array>
    	<key>EnvironmentVariables</key>
    	<dict>
    		<key>PATH</key>
    		<string>/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
    	</dict>
    	<key>RunAtLoad</key>
    	<true/>
    </dict>
    </plist>

Make sure the file is owned by root:

    sudo chown root /Library/LaunchDaemons/boot2docker.xhyve.plist

Then launch it for the first time with:

     sudo launchctl load /Library/LaunchDaemons/boot2docker.xhyve.plist

After this it should automatically start on boot.