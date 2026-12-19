FC = gfortran

CFLAGS = 

SOURCES = main.f90 verlet.f90 accelmod.f90
OBJECTS = $(subst .f90,.o,$(SOURCES))

PROGRAM = orbitsim

$(PROGRAM): $(OBJECTS)
	$(FC) $(CFLAGS) -o $@ $^ && mv ./orbitsim ../run

%.o %.mod: %.f90
	$(FC) $(CFLAGS) -c -o $*.o $<
	@touch $@

verlet.o: accelmod.mod
main.o: verlet.mod

.PHONY: clean
clean:
	rm -rf *.o *.mod