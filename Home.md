Welcome to the HPE OneView Hubot project.  To run this project locally please visit the [Quickstart](Quickstart) guide.  If you are interested in contributing to this project please read the [Getting Started](Getting-Started-for-Developers) guide.

The HPE OneView Hubot script currently supports a limited number of operations.  The list below describes the most basic ways of interacting with HPE OneView with the Hubot script.

**Server Hardware**
* turn/power on/off _hardware-name_
* get/list/show all hardware
* get/list/show all critical/warning/ok/disabled hardware
* get/list/show all powered on/powered off hardware
* get/list/show _hardware-name_ utilization (CPU and network)
* get/list/show _hardware-name_ all utilization (CPU, temp, power and network)
* get/list/show _hardware-name_
* get/list/show all hardware with uuid light (on/off)
* get/list/show hardware with asset tag (asset tag name)
* get/list/show hardware with profiles
* get/list/show hardware (without/with no) profiles

**Server Profile Templates**
* get/list/show all templates
* get/list/show available targets for _template-name_
* get/list/show profiles using _template-name_
* deploy/create num profile(s) from/using _template-name_
* flex _template-name_ by num profile/profiles/hardware/servers
* undeploy/remove num profile(s) from _template-name_
* undeploy/remove num server(s) from _template-name_
* fix compliance issues for _template-name_

**Server Profiles**
* get/list/show all profiles
* get/list/show _profile-name_
* get/list/show all ok/warning/critical/disabled profiles
* get/list/show _profile-name_ compliance
* update/make _profile-name_ compliant
* turn/power on/off _profile-name_

**Alerts**
* get/list/show all active/locked/cleared critical/warning/ok/disabled alerts from today/last 7 days/last 30 days
* get/list/show last _number_ alerts

**Miscellaneous**
* show (oneview) dashboard
