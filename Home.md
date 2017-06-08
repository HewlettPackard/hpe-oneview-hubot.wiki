Welcome to the HPE OneView Hubot project.  To run this project locally please visit the [Quickstart](https://github.com/HewlettPackard/hpe-oneview-hubot/wiki/Quickstart) guide.  If you are interested in using or contributing to this project please read the [Getting Started](https://github.com/HewlettPackard/hpe-oneview-hubot/wiki/Getting-Started-for-Developers) guide.

The HPE OneView Hubot script currently supports a limited number of operations.  The list below describes the most basic ways of interacting with OV with the Hubot script.

**Server Hardware**
* turn/power on/off _hardware-name_
* get/list/show all hardware
* get/list/show _hardware-name_ utilization (CPU and network)
* get/list/show _hardware-name_ all utilization (CPU, temp, power and network)
* get/list/show _hardware-name_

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
* get/list/show _profile-name_ compliance
* update/make _profile-name_ compliant
* turn/power on/off _profile-name_