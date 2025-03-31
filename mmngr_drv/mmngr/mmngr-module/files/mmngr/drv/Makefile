CFILES = mmngr_drv.c

obj-m += mmngr.o
mmngr-objs := $(CFILES:.c=.o)

ccflags-y	+= -D MMNGR_SALVATORX
ccflags-y	+= -D MMNGR_SSP_DISABLE
ccflags-y	+= -D IPMMU_MMU_DISABLE
ccflags-y	+= -I$(KERNELSRC)/include ./

all:
	make -C $(KDIR) M=$(PWD) modules

modules_install:
	$(MAKE) -C $(KDIR) M=$(PWD) modules_install

clean:
	make -C $(KDIR) M=$(PWD) clean
