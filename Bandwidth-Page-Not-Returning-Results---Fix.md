If you're having trouble with the bandwidth page, it's due to a bug found in the python script (https://github.com/sivel/speedtest-cli/issues/155). You just need to edit the file `$SPLUNK_HOME/etc/apps/homemonitor/bin/speedtest_cli.py` and add the following entry (https://www.speedtest.net/speedtest-servers.php) to this stanza (around line 422):

>     422     urls = [
>     423         'https://www.speedtest.net/speedtest-servers.php',
>     424         '://www.speedtest.net/speedtest-servers-static.php',
>     425         '://www.speedtest.net/speedtest-servers.php',
>     426         '://c.speedtest.net/speedtest-servers-static.php',
>     427         '://c.speedtest.net/speedtest-servers.php',
>     428     ]

