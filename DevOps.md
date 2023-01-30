

## Ansible
* Ansible is a tool in a DevOps environment for helping you manage servers 
* It allows you to write a script to describe the installation and have it deploy to multiple servers 
    * This means you don't have to manually install it on each server, one by one
* The main things it helps with are:
    * IT automation: instructions are written to automate the IT professional's work
    * Configuration management: consistency of all systems in the infrastructure is maintained 
    * Automatic deployment: applications are deployed automatically on a variety of environments 

#### Pull / push configuration
* Pull configuration is where nodes check with the main server periodically and fetch configurations from it
    * Each server has client software to connect / communicate with the main server 
* Push configuration is where the main server pushes configuration to the nodes 
    * Don't have to install a client; requires less overhead 
* **Ansible is a push configuration setup **


#### Ansible architecture 
* The local machine where Ansible is installed and where you'll do all the script writing
    * It is in charge of pushing things out to the remote server 
* The nodes are the servers to be configured. They are controlled by the local machine 
* Modules are the configurations pushed to the nodes
    * These configuration code files are called playbooks 
* The local machine also has an inventory it manages
    * The inventory is a document that groups the nodes under specific labels 
* 




