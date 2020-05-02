Enable the SSH service on a port of your choice and check that you're using the selection of encryption algorithms with the highest security level:

![](https://github.com/biocoder-frodo/SynoDuplicateFolders/raw/master/wiki-images/dsm-control-panel-terminal-ssh-settings.png)

To enable login using a private and public key pair, follow [this](https://www.synology.com/en-global/knowledgebase/DSM/tutorial/Management/How_to_log_in_to_DSM_with_key_pairs_as_admin_or_root_permission_via_SSH_on_computers) instruction from Synology:

[How to log in to DSM with key pairs as admin or root permission via SSH on computers](https://www.synology.com/en-global/knowledgebase/DSM/tutorial/Management/How_to_log_in_to_DSM_with_key_pairs_as_admin_or_root_permission_via_SSH_on_computers)

## PuTTY, PuTTYgen, Pageant
After you've set this up, you can open your Putty key file (.ppk) in Pageant, enter the pass-phrase once, and then login to your NAS with PuTTY or any other Pageant compatible client.

## SynoDuplicateFolders and SSH.NET
SynoDuplicateFolders is not Pageant compatible and needs key files in a format that SSH.NET can read.
Once you have created your private key with PuTTYgen, you need to export it to ssh.com format. In PuTTYgen, go to Conversions... and click the 'Export ssh.com key'.

