# Meta DAT camera stream FOV measurements

Evidence for feature requests filed on facebook/meta-wearables-dat-android.

- `fov-side-by-side.png` - native capture (~88 deg horizontal) vs DAT stream at VideoQuality.HIGH (52.7 deg), same Ray-Ban Meta unit, same scene, lens 36 inches from the wall.
- `take1_frame.png` - DAT stream frame, 720x1280 (VideoQuality.HIGH).
- `take2_frame.png` - native capture frame, 1552x2080.

Method: tape measure across the wall at lens height; FOV = 2*atan((w/2)/d); the tape's foot markers give scale ground truth and lens distortion is handled by integrating the tape's local tick period across the frame.
