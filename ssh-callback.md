(I should probably look at other people's wikis to see how the are done...)

Here's a wiki! I'm dumping my readme doc here as well as some notes:

ssh-callback

This script creates a reverse shell using netcat over SSH...

Requirements:

* Physcial access to remote network (Beware the legal/ethical issues playing with networks you don't have permission)
* A device on which to run this script, either via CRON or rc.local
* A home server that can accept the SSH callback connections using Public/Private keys (RSA, etc)
* SSH client on remote device
* NetCat (nc) on remote device

Here is how I loaded this in my /etc/rc.local file to run at boot time:
<p><code><pre>
until ping -nq -c3 8.8.8.8; do
     sleep 5
   done
   \#
   \/bin\/bash \/root\/callback.sh
   \)\&
</pre></code></p>
If all goes well, you should be able to verify the connection on home server using netstat, then connect to the reverse tunnel using SSH to localhost <whatever-port>.

USE SSH KEYS!!!!! You should be doing this anyway, but it's really the only way this is going to work without some physical access.