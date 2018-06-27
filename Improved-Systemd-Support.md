### Enable services via socket

Currently, the Services Manager dialog allows to enable or disable a service by using the "Enable/Disable" button. This button simply changes the service to be enabled "on boot" (enable) or "manually" (disable). But some services also supports be activated via socket. For this case, the "Enable/Disable" button is not useful, so it needs to be adapted.

#### Replace button by combo-box

The less aggressive change from UI point of view might be to replace the current "Enable/Disable" button for a combo-box with 2 or 3 options (depending on the selected service supports sockets activation). So, that combo-box would have the following options:

- On Boot
- On Demand
- Manually

The option "On demand" only is shown when the service can be activated via socket. And also, the current enable mode for the selected service is pre-selected in the combo-box when changing between services in the list.

[[/images/services-manager-start-menu-button.png|Services Manager List 'Start' Combo-Box]]
