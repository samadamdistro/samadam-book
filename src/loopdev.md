# Loop device image

```sh
dd if=/dev/zero of=$BUILDROOT/samadam.img bs=1024k count=10240
```

Then create the loop device:

```sh
sudo losetup --find --show $BUILDROOT/samadam.img
```

When doing this subsequent times, for instance, after a reboot or otherwise detaching a loop device, or if you want to create a loop device backed by an already partitioned disk image, use:

```sh
sudo losetup --find --show --partscan $BUILDROOT/samadam.img
```

We then need to partition this device. To support UEFI booting, it will be a GUID partition table with a EFI system partition. Note that this assumes the loop device created was `loop0`, which will only be the case if you did not already have other loop devices. You may need to adjust the commands to ensure you are not corrupting a pre-existing loop device.

*DO NOT copy and paste these commands blindly!*

```sh
sudo parted -s /dev/loop0    mklabel gpt
sudo parted -s /dev/loop0 -a optimal mkpart "ESP"  fat32 1MiB   261MiB
sudo parted -s /dev/loop0    set 1 esp on
sudo parted -s /dev/loop0 -a optimal mkpart "root" ext4  261MiB 100%
```

Now create the filesystems:

```sh
sudo mkfs.fat -F32 /dev/loop0p1 &&
sudo mkfs.ext4     /dev/loop0p2
```

For now, we only need to mount the root filesystem and not the EFI system partition:

```sh
sudo mount /dev/loop0p2 $BUILDROOT/sarootfs
```