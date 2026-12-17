# Toolchain prefix: override from the environment or command line, e.g.
#   make CROSS_COMPILE=aarch64-linux-gnu-    (Debian toolchain)
CROSS_COMPILE ?= aarch64-linux-
CC      := $(CROSS_COMPILE)gcc

CFLAGS  ?= -Wall -Wextra -O2
PICFLAGS := -fPIC

APP     := hello
LIB     := libmessage.so

.PHONY: all clean
all: $(APP) $(LIB)

# Library object: position-independent code for the shared library
message.o: message.c message.h
	$(CC) $(CFLAGS) $(PICFLAGS) -c -o $@ $<

# Shared library (SONAME lets the loader record the right NEEDED name)
$(LIB): message.o
	$(CC) $(LDFLAGS) -shared -Wl,-soname,$(LIB) -o $@ $^

# Application object
main.o: main.c message.h
	$(CC) $(CFLAGS) -c -o $@ $<

# Link against the library by name; $ORIGIN makes the loader look in
# the executable's own directory at runtime.
$(APP): main.o $(LIB)
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f $(APP) $(LIB) *.o
