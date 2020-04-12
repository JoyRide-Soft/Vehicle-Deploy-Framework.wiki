# Actions Customization

The action to perform on the vehicle can be customized again inside the vehicle's config. There are 5 values for each actions you can change:
1. `displayText [string]`: The text to display for the action. (Default: "Deploy the camp", "Pack the camp")
2. `showWindow ["true"|"false"]`: Whether or not to show the action pop on the window. (Default: "false")
3. `priority [number]`: The priority of the action, higher the number, the higher in the action menu. (Default: 0)
4. `radius [number]`: How far can the player be from the center/selection to be able to perform the action (in meters). (Default: 5)
5. `selection [string]`: If specified, the center is at the named selection, otherwize, the center of the vehicle. (Default: "")
