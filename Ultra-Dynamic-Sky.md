You can add a volumetric sky to your map using the *Ultra Dynamic Sky* blueprint.
> This blueprint is located in the `Environments/Sky/Blueprints` folder.

![Place Blueprint](https://github.com/tracerinteractive/TaskForce/assets/43829991/9cf116e6-6c85-40e2-b96e-80da087c3700)

### Lighting

This will be details about the lighting settings.

#### :warning: Skylight Mobility

For performance reasons, the default engine settings do not enable Lumen Global Illumination at this time. Therefore it is recommended that you do not use this feature on your maps for the time being. However this will cause **shadow artifacts** unless you change the skylight mobility from *Movable* to *Stationary* in your sky blueprint.

![Skylight Mobility](https://github.com/tracerinteractive/TaskForce/assets/43829991/7953f460-aa14-4cd9-a18e-f3f20b02ce28)
> You can type "mobility" into the search to quickly find the settings.

### Clouds

This will be details about the cloud settings.

### Weather

You can add real-time weather to your map using the *Ultra Dynamic Weather* blueprint.