# INTERNET SPEED TEST APP - CLI

https://www.microhost.com/docs/tutorial/command-line-internet-speed-tests-in-centos-7/

Step 1 : login to your root account

Step 2. Then enter the following command to install Python.

 # yum install -y python 

Step 3. Enter the following command after installing Python to download SpeedTest-Cli on your server.

 #   wget -O speedtest-cli https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py 

Step 4. To give the SpeedTest tool executable access, run the following command after downloading it.

 # chmod +x speedtest-cli 

Step 5. After you've completed the preceding steps, type the following command to begin the speed test.

 # ./speedtest-cli 
