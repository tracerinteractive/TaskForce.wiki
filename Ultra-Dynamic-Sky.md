You can add a volumetric sky to your map using the *Ultra Dynamic Sky* blueprint.
> This blueprint is located in the `Environments/Sky/Blueprints` folder.

![Place Blueprint](https://github.com/tracerinteractive/TaskForce/assets/43829991/9cf116e6-6c85-40e2-b96e-80da087c3700)

### Lighting

This will be details about the lighting settings.

![Sun Settings](https://github.com/tracerinteractive/TaskForce/assets/43829991/efce171c-ab14-4860-b3c3-788e38daeedd)

#### Skylight Mobility
> :warning: This is an important bug fix!

For performance reasons, the default engine settings do not enable Lumen Global Illumination at this time. Therefore it is recommended that you do not use this feature on your maps at this time. However this will cause **shadow artifacts** unless you change the skylight mobility from *Movable* to *Stationary* in your sky blueprint.

![Skylight Mobility](https://github.com/tracerinteractive/TaskForce/assets/43829991/36afd4f2-f7f4-4413-9635-6077b3540c6c)
> You can type "mobility" into the search to quickly find this setting.

### Clouds

This will be details about the cloud settings.

![Cloud Settings](https://github.com/tracerinteractive/TaskForce/assets/43829991/ae1976fd-a19c-4482-a4d0-750d22d56d50)

### Weather

You can add real-time weather to your map using the *Ultra Dynamic Weather* blueprint.

![Weather Presets](https://github.com/tracerinteractive/TaskForce/assets/43829991/f5e9d129-99d5-4cb7-a12d-c0891ce0af74)
