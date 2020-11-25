### v0.19.0

Release Date: TBA

## Changes
- Changed MessageBox handling to be a system handler that is added.
- General refactoring of the Engine/Scene/View information flow, cleaning up redundant references. Making way for an understandable interface implementation.
- Removed cardinal direction constants, change motion based on angle in degrees, which is more sane and flexible.

## Fixed
- Corrected a bug that prevented Actor destinations from being processed.