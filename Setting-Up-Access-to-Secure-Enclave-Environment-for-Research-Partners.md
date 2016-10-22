## Researcher Setup Instructions

**Setting up new access for new researchers currently requires coordination between the Research Manager and Enclave Data teach asset.**

### VPN Access Setup

The first step is setting up any researcher with a VPN account. The steps for this are documented by current Open Research Manager (Nitya).

### SSH Access Setup
* **Part 1:** Generate an SSH private/public keypair (OS X instructions), done by Research Manager:
   * First ask researcher if they have an SSH keypair. The researcher can check by opening up the "Terminal" program on their Mac, and running the following command: `cat ~/.ssh/id_rsa.pub`. If there is text output, then they have a keypair already. If they do, have the user copy and paste the output value of the public key to Slack, or in an e-mail, or some other delivery mechanism. This data doesn't require a secure delivery mechanism. If the researcher has a key-pair, skip to the last step of Part 1.
   * If the researcher doesn't have an SSH key-pair, they can generate one by opening up the "Terminal" program (under Applications -> Utilities -> Terminal), and running this command: `ssh-keygen`. Press enter for all prompts that pop-up. Once complete, have the researcher run `cat ~/.ssh/id_rsa.pub`, and send the output of that file to the research manager. **DO NOT EVER ASK FOR THE CONTENTS OF ~/.ssh/id_rsa FILE. IF ANYONE GETS A HOLD OF THIS, THE USER ACCOUNT CAN BE CONSIDERED COMPROMISED.**
   * Once the research manager has the public key, they need to pass it along, as well as a username for the research partner to the Enclave Data Tech Asset.
* **Part 2:** Create Research User and Setup SSH Key Auth on Data Node, done by Tech Asset:
   * Add user and public key to Ansible data node role playbook for specific research group.
   * Run Ansible playbook against data node.
   * Provide ssh login string, including IP of the data-node for the researcher to Research Manager.
   * Have Research Manager test their login to data node to ensure end-to-end setup and connectivity.
* **Part 3:** Contact Researcher to Test Connectivity, done by Research Manager:
   * Once the tech asset has confirmed setup of the new user on the appropriate data, contact researcher to test connectivity to their data node. 
   * Have the researcher start their VPN session, and then using the terminal program, have them enter in the SSH login string provided by the tech asset into their "Terminal" program. The first time the user connects, there's a prompt for if they want to accept connecting to the server, have them type `yes`. This is a one time prompt. If the researcher can connect, then they should be successfully setup. If there are issues, reach out to the tech asset to troubleshoot.