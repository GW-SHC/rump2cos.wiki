Platform specific makefiles are located within rumprun/platform/<platform>
Composites would be: rumprun/platform/cos/makefile

Makefile needs to include:
../../config.mk
../../global.mk
../Makefile.inc
config.mk

Copy most of the structuring of the hw makefile, be sure to add cos platform to the list of supported platforms.

Need to add in a rumprun/libbmk_rumpuser/cos directory