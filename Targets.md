It is possible to add targets and scan them with nmap and/or masscan from the GUI, some defaults scan profiles are already available as well. 
It is possible to import XML scanners result from the main menu.

There is also a shodan-api's script (smap.py) that let the tester importing target's data directly from shodan. It is located inside the scripts directory and it require a shodan api key inside conf/shodan.conf in order to work.

By default all the scan output are stored inside the "/tmp" directory , then the output is imported in the session file and deleted.