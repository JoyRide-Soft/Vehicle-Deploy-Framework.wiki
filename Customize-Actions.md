# Actions Customization

The action to perform on the vehicle can be customized again inside the vehicle's config. There are 5 values for each actions you can change:
1. `displayText [string]`: The text to display for the action. (Default: "Deploy the camp", "Pack the camp")
2. `showWindow ["true"|"false"]`: Whether or not to show the action pop on the window. (Default: "false")
3. `priority [number]`: The priority of the action, higher the number, the higher in the action menu. (Default: 0)
4. `radius [number]`: How far can the player be from the center/selection to be able to perform the action (in meters). (Default: 5)
5. `selection [string]`: If specified, the center is at the named selection, otherwize, the center of the vehicle. (Default: "")

### The config has to be inside of the vehicle's root class like so:
```c++
class CfgVehicles {
	class Your_Vehicle_Class {
		// Your configs
		...

		// Actions configs
		class JRS_UserActions {
			class Vehicle_Deploy {
				class Camp_Deploy {
					priority = 0;
					showWindow = "false";
					displayText = "Deploy the camp";
					selection = "";
					radius = 5;
				};
				class Camp_Pack : Camp_Deploy {
					displayText = "Pack the camp";
				};
			};
		};
	};
};
```
