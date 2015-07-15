1. Run make within the cos application within rump2cos/apps/cos
    a. This cos.bin is the rump kernel that will be compiled in with composite
2. Copy cos.bin to rump2cos/composite/src/components/implementation/no_interface/unikernboot/
3. Compile composite: make clean; make; make cp. *make clean will leave the cos.bin in place*
4. Run the buildcosrump script to link the cos.bin and unikernel.o into rumpcos.o and automatically copy it to the Transfer directory
5. Within the Transfer directory $cp rumpcos.o llboot.o
6. locate unikernboot.sh and copy it into Transfer
7. $./qemu.sh unikernboot.sh