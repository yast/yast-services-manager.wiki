### Improving the Services List

Nowadays, the services list is in need of some improvements and fixes. Perhaps, the most important
problem is that it lacks of support for "On Demand" services (activated via sockets). But,
additionally, we would like to propose other UI improvements.

Here is the currnet UI:

[[/images/services-manager-current.png|Current Services Manager UI]]

You can find an screenshot of the proposed UI below:

[[/images/services-manager-proposed-gui-01.png|Services Manager UI Proposal]]
[[/images/services-manager-proposed-tui-01.png|Services Manager UI Proposal 80x24 textmode]]

Let's explore the changes.

#### Enabling Services via Socket (On Demand)

Currently, the Services Manager dialog allows to enable or disable a service by using the
"Enable/Disable" button. This button simply changes the service to be enabled "on boot" (enable) or
"manually" (disable). But some services also support on demand activation. For this case, the
"Enable/Disable" button is useless.

The less aggressive change from UI point of view might be to replace the current "Enable/Disable"
button for a combo-box with 2 or 3 options (depending on the selected service supports sockets
activation). So, that combo-box would have the following options:

- On Boot
- On Demand
- Manually

The option "On demand" only is shown when the service can be activated via socket. And also, the
current enable mode for the selected service is pre-selected in the combo-box when changing between
services in the list.

#### Show Real Status

The "Active" was designed in the pre-systemd era and it is too simplistic. Nowadays, systemd
services can be in different status beyond "active" and "inactive". So instead of mapping those
values, we might consider showing the real status (like `active (exited)`).

#### Update "Start/Stop" Buttons Labels

The "Start/Stop" buttons label should be updated depending on the service which is already selected.
For instance, if a service which is stopped is selected, the button label should be "Start". And
viceversa.

#### Add a Restart Button

A `Restart` button might be handy, although the user is able to push the Start/Stop button twice.

#### Logs Viewer

When some service fails to start/stop, it is useful to have access to service logs. Adding a "Show
Logs" might be handy.

*TODO: include a screenshot of the log viewer.*

### Socket Support in Specialized YaST Modules
Currently there is three YaST modules that allow to configure service enablement/disablement that also have socket support. This means it should allow user to configure also start on demand. 

#### yast2-ftp-server
Already adapted and working. Done as part of xinetd drop.

#### yast2-isns
Currently mention start on boot, but in fact inside enable socket, so it is more start on demand. To extend it to support all three options I expect it will need like 1 manday.

#### yast2-iscsi-client
Currently mention start on boot, but inside do huge mixture of enablement for various services and sockets. Extending to support both on demand and on boot is quite risky here as it is not much clear what is dependencies between services and sockets and also what have to be really enabled or not ( I expect that ideally iscsi will use single service with dependencies ). I expect that it needs more intensive research about all that services and sockets for iscsi.

### AutoYaST Support

Currently, AutoYaST does not support services activation via sockets, so we might need to extend the
[services-manager](https://susedoc.github.io/doc-sle/develop/SLES-autoyast/html/configuration.html#CreateProfile.Services)
section in order to support them.

However, this section is processed during 1st stage, so an installer update (self-update) will be
needed in order to offer that feature to our users.
