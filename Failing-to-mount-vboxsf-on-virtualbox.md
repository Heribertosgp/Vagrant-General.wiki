<h1>Failing to mount vboxsf with virtualbox on linux guest</h1> 

<p>If you get this error message:</p>
<p>mount: unknown filesystem type 'vboxsf'</p>
<p></p>
<p> First be sure that you have installed the last version of Virtual Box and the module "Guest additions".</p>
<p> Ensure that your user name is on vboxsf on the host <p/>
<pre>
<code>
$sudo gpasswd -a host_user_name vboxsf
</code>
</pre>
<h2>Explanation</h2>
<p>You need to be authorized to mount the synced files, once your username is on the group the problem is solved.</p>
<p></p>
<p>Another solution is the one given by VirtualBox</p>
<pre>
<code>
sudo ln -s /opt/VBoxGuestAdditions-4.3.10/lib/VBoxGuestAdditions /usr/lib/VBoxGuestAdditions
</code>
</pre>

<a href="https://forums.linuxmint.com/viewtopic.php?t=130047">Source from Mint Forum</a>

<a href="https://github.com/hashicorp/vagrant/issues/6769">Closed issue from official site </a>

<a href="https://www.virtualbox.org/ticket/12879">Source from VirtualBox</a>



