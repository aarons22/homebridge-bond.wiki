# WORK IN PROGRESS
I've already migrated my Bond so I don't have a great way to validate these steps. Any and all feedback is appreciated!

### Migration Guide

For those who use this plugin prior to 2.0.0, you will likely need to re-configure your accessories to work with the new API. Please complete the following steps:

- Ensure your Bond is on firmware version 2.0+
- Stop homebridge
- Run this command in Terminal: `rm -rf ~/.homebridge/accessories/cachedAccessories`
   - NOTE: This may affect other plugins you have installed, but they _should_ just re-initialize. Please let me know if you run into issues here
- Start homebridge

