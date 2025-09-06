# EBS_Volume
in-depth detailing and understanding of EBS volume, regarding its mounting, use case, persistent. 

# task: 1 -> mounting EBS volume to the existing EC2 instance
- the newly created volume should be in the Availability zone as of instance
- the newly created EBS vokume should be attached to EC2 instance using console or CLI
- aws ec2 attach-volume --volume-id <volume-id> --instance-id <instance-id> --device /dev/xvdf
- We need to attach from inside after attaching through console or CLI
- SSH into instance and use **lsblk** command to discover attached disks.
- Check if the device is empty:
  - we need to check the disk whether any data persists using: **file -s /dev/xvdf**
- If output shows “data,” proceed to formatting otherwise if formatting already gets ext4 kind of data.
- Format the volume:
  - sudo mkfs -t ext4 /dev/xvdf
  - Or for XFS, use sudo mkfs -t xfs /dev/xvdf.
- Create a mount point:
  - sudo mkdir /newvolume
- Mount the volume:
  - sudo mount /dev/xvdf /newvolume/
- Verify:
  - df -h /newvolume

- Detaching Volumes
  - Always unmount from the OS before detaching in AWS to avoid data loss:
  - sudo umount /dev/xvdf
    
# To persist volume attached to instance after restart we need to add them in fstab
- go the /etc/fstab you will be default instance volume details while will be like boot and root
- we need to add our newly created volume to fstab file so that when ever instance is been restarted automatically new ebs volume will persists.
- Assign a Label to Your New Volume:
  - sudo e2label /dev/xvdf <yourlabelname>
- Verify the Label:
  -  sudo blkid /dev/xvdf
- Add the Label Entry to /etc/fstab:
  - sudo vim /etc/fstab
  - LABEL=data /newvolume ext4 defaults,nofail 0 2
-  Mount and Verify:
  - sudo mount -a
- Check that mount worked:
  - df -h /newvolume

this way the new EBS volume will persists after restarting instance.


