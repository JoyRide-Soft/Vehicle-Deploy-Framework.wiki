# How to add objects to you mod's vehicles?
Compatibility: `v0.0.1`

#### _**I know it might be more interesting to scroll through it without reading the paragraphs, but trust me, every paragraph is important. I have simplified it as much as I can so it's not boring and contains all needed information.**_

***

# Very Simple Process

This is all done in you're vehicle's class inside of the CfgVehicles class. Before you see the example, you have to understand what data the objects have to get in order to work properly:
* Type : The object's type i.e.: CamoNet_BLUFOR_big_F.
* Position : The object's position relative to the vehicle's model origin (using `modelToWorldVisual`).
* Direction : The offset from the vehicle's heading.
* DeployTime: The time it takes to deploy the object (WIP, not functional for v0.0.1)
* PackTime: The time it takes to pack the object (WIP, not functional for v0.0.1)
* Name (optional, no effects (v0.0.1), for debugging purposes)

The hierarchy:
```c++
class CfgVehicles {
	class Your_Vehicle {
		displayName = "lorem ipsum"; // Your configs
		...
		class EventHandler {
			init = "[_this select 0] call JRS_fnc_initVehicle"; // Add the actions on the vehicle.
		};
		class JRS_DeployItem {
			class You_Name_This_Class {
				name = "Lorem ipsum dolor sit amet"; // Doesn't matter, can be whatever.
				type = "Item_Core"; // The object's type (example above).
				position[] = { x, y, z }; // The object's position relative to the vehicle.
				direction = 0; // The object's Z rotation relative to the vehicle's heading.
				deployTime = 15; // Time to deploy.
				packTime = 10; // Time to pack.
			};
			// It supports multiple objects.
			class Another_Object {
				...
			};
		}
	};
};
```