# iothread-vq-mapping
This patch enables advanced iothread-vq-mapping for virtio-blk devices in Proxmox VE 9.2.

Read more: https://blogs.oracle.com/linux/post/virtioblk-using-iothread-vq-mapping


Installation:

To upgrade Proxmox VE 9.x to the exact ISO release version 9.2.2, which is compatible with my iothread-vq-mapping patches, you can use the following script: https://github.com/dominiaz/proxmox-upgrade-version-pinning

git clone https://github.com/dominiaz/iothread-vq-mapping

cd iothread-vq-mapping

cp /usr/share/perl5/PVE/QemuServer/Drive.pm       /usr/share/perl5/PVE/QemuServer/Drive.pm.backup

cp /usr/share/perl5/PVE/QemuServer/DriveDevice.pm /usr/share/perl5/PVE/QemuServer/DriveDevice.pm.backup

cp /usr/share/perl5/PVE/QemuServer.pm             /usr/share/perl5/PVE/QemuServer.pm.backup

cp /usr/share/pve-manager/js/pvemanagerlib.js     /usr/share/pve-manager/js/pvemanagerlib.js.backup


PVE 9.2


apt install patch

patch /usr/share/perl5/PVE/QemuServer/Drive.pm       < Drive-9.2.patch

patch /usr/share/perl5/PVE/QemuServer/DriveDevice.pm < DriveDevice-9.2.patch

patch /usr/share/perl5/PVE/QemuServer.pm             < QemuServer-9.2.patch

patch /usr/share/pve-manager/js/pvemanagerlib.js     < pvemanagerlib-9.2.patch

systemctl restart pvedaemon pveproxy


Usage:


Just add VQ Mapping (2-16) to your drive configuration over Proxmox Web Interface

Compatibility: RAW/LVM drive image only. QCOW2/LVM-Thin is now unsupported by QEMU.

Test results:

fio --name=randread --rw=randread --bs=4k --size=1G --numjobs=32 --iodepth=32 --time_based --ioengine=libaio --direct=1 --group_reporting --runtime=60s --filename=/root/tmp.fio

fio 4k randread with old official iothread=1: 200k IOPS on VM Guest.

fio 4k randread with iothread_vq_mapping=8: 800k IOPS on VM Guest.

Clone/Backup/Snapshot works with new iothread_vq_mapping parametr.
