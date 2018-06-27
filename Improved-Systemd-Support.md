### Enable services via socket

Currently, the Services Manager dialog allows to enable or disable a service by using the "Enable/Disable" button. This button simply changes the service to be enabled "on boot" (enable) or "manually" (disable). But some services also supports be activated via socket. For this case, the "Enable/Disable" button is not useful, so it needs to be adapted.

#### Replace button by combo-box

The less aggressive change from UI point of view might be to replace the current "Enable/Disable" button for a combo-box with 2 or 3 options (depending on the selected service supports sockets activation). So, that combo-box would have the following options:

- On Boot
- On Demand
- Manually

The option "On demand" only is shown when the service can be activated via socket. And also, the current enable mode for the selected service is pre-selected in the combo-box when changing between services in the list.

[[/images/services-manager-start-menu-button.png|Services Manager List 'Start' Combo-Box]]

### Socket Support in Specialized YaST Modules
Currently there is three YaST modules that allow to configure service enablement/disablement that also have socket support. This means it should allow user to configure also start on demand. 

#### yast2-ftp-server
Already adapted and working. Done as part of xinetd drop.

#### yast2-isns
Currently mention start on boot, but in fact inside enable socket, so it is more start on demand. To extend it to support all three options I expect it will need like 1 manday.

#### yast2-iscsi-client
Currently mention start on boot, but inside do huge mixture of enablement for various services and sockets. Extending to support both on demand and on boot is quite risky here as it is not much clear what is dependencies between services and sockets and also what have to be really enabled or not ( I expect that ideally iscsi will use single service with dependencies ). I expect that it needs more intensive research about all that services and sockets for iscsi.