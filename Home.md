**# Web Server Configuration Script**
**## Introduction**
This Bash script automates the configuration of a local web server, ensuring external access, updating Windows Firewall rules, and configuring port forwarding on a router.

**# Configuration Parameters**
Before running the script, make sure to configure the following parameters:

**XAMPP_CONF_FILE**: Path to the XAMPP Apache configuration file.
FIREWALL_RULE_NAME: Desired name for the Windows Firewall rule.
**ROUTER_IP**: IP address of the router.
**ROUTER_USERNAME**: Username for router login.
**ROUTER_PASSWORD**: Password for router login.
**# Functions**
update_xampp_config()
**Purpose:** Enables external access in the XAMPP configuration by updating the listening IP and port.
**Usage:** update_xampp_config
update_firewall_rules()
**Purpose:** Checks and creates a new Windows Firewall rule to allow incoming traffic on port 80.
**Usage:** update_firewall_rules
configure_port_forwarding()
**Purpose:** Configures port forwarding on the router for external access to port 80.
**Usage:** configure_port_forwarding
**Usage**
# Clone the Repository:

bash
Copy code
git clone https://github.com/MrBug123/automated-web-server-configuration.git
cd automated-web-server-configuration
Edit the Script:

Set your configuration parameters in the script.
Make the Script Executable:

**# Run the Script:**

bash
Copy code
./your_script.sh
# **Important Notes**
**Use this script responsibly, and understand the security implications.**
**Review and customize the script based on your specific environment.**
**Always test the script in a controlled environment before deploying it in a production setting.**