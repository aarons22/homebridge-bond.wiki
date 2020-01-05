# Clearing Cached Accessories
There are some instances where clearing cached accessories will fix issues from version to version. To clear cached accessories:

- Stop homebridge
- Run this command in Terminal: `rm -rf ~/.homebridge/accessories/cachedAccessories`
   - NOTE: This may affect other plugins you have installed, but they _should_ just re-initialize. Please let me know if you run into issues here
- Start homebridge

