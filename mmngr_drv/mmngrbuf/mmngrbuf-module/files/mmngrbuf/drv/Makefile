CFILES = mmngr_buf_drv.c

obj-m += mmngrbuf.o
mmngrbuf-objs := $(CFILES:.c=.o)

ccflags-y	+= -I$(KERNELSRC)/include ./

all:
	make -C $(KDIR) M=$(PWD) modules

modules_install:
	$(MAKE) -C $(KDIR) M=$(PWD) modules_install

clean:
	make -C $(KDIR) M=$(PWD) clean

