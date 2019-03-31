Created by @Respio#4122

With this script you could calculate the balance of your VPS Node (including balance, immature balance and staking).

**1.** Install the script: wget https://github.com/artax-committee/Script-XAX-Balance.git

**2.** sudo chmod +x install_artax_mn.sh

**3.** Modify the variable PATH_TO_BINARIES according to the place you have xax.cli, ending it in "/".
If xax.cli is in yout PATH (for example /usr/local/bin) leave the variable empty like this: PATH_TO_BINARIES=
You may need to install bc: sudo apt install bc

**4.** You may store in a log file the daily progress of the balance in your node using this script in a cron job:
Edit the crontab: crontab -e Add this line in it:
@daily date >>/root/.xax/balance.log; /root/xax-balance.sh | tail -n2 >>/root/.xax/balance.log
Exit saving it with Ctrl-x.
If the script is not in  /root then change the /root/xax-balance.sh part accordingly.
It will store the progress of the node in /root/.xax/balance.log  If you want it stored in another place or with another name change that part accordingly.
 
