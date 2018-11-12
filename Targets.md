Targets are stored inside the session file, it is possible to add targets from the GUI, some defaults scan profiles are already available as well. 
It is also possible to import tools output files from the main menu.

There is a shodan-api's script (smap.py) that let the tester importing target's data directly from shodan. It is located inside the scripts directory and it require a shodan api key inside ![conf/shodan.conf](https://github.com/r3vn/badKarma/blob/master/conf/shodan.conf) in order to work.

By default all the scan output are stored inside the "/tmp" directory , then the output is imported in the session file and deleted.