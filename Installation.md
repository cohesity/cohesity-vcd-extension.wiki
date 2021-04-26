To install the vCD plugin, follow these steps:

1. Login to Github and navigate to the [Release section](https://github.com/cohesity/cohesity-vcd-extension/releases) and download the **dataProtection.zip** file. 
2. Run the following commands to extract the contents of this zip to a directory called dataProtection and change directory to this directory.
    <br/>
   `unzip dataProtection.zip`
    <br/>
   `cd dataProtection`
3. Enter the vCD details in **ui_ext_api.ini** file. Make sure the user is VCD system administrator.
   Example:
    <br/>
   `vcduri=https://<vcd-fqdn>`
    <br/>
   `username=<system-user-id>`
    <br/>
   `organization=System`
    <br/>
   `password=<user-password>`
4. Run the following command to deploy the plugin.
    <br/>
    `python deploy.py deploy` 
    <br/>    <br/>
   To view the Cohesity extension, log in to vCD, click ![hamburger_menu](images/hamburger_menu.png), the extension is visible as **Data Protection**.
    <br/>
   <img src="images/vcd_extension.png" alt="vcd extension" style="zoom:60%;" />