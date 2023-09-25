A hard drive is a non-volatile device that can store a lot of information.
- Can be mounted inside the computer or attached externally
- Uses double-sided magnetic disks (called platters) to store data
- Each platter has two read/write heads that float on a cushion of air without touching the surface of the platter
- Data is written by using electromagnetism (A charge is applied to the read/write head to create a magnetic field)
- The platter has magnetic particles that are affected by the read/write head's magnetic field, allowing 1s and 0s to be "placed" onto the drive.
- Typically, has 2 motors, one to turn the platters and one to move the read/write heads (this many moving parts creates failure points, something [[SSD]] technology fixes)
- Spins at different RPMs depending on the drive (common speeds include 5400, 7200, 10000, and 15000 RPM)
- The faster the RPM the faster the transfer rate but also higher the cost
- If the read/write head touches the platter a head crash occurs, it can damage the platters or the head, causing corrupt data.

![[Hard Drive.png]]
# Cylinders, Tracks, Clusters, and Sectors

The surface of a platter is metallic and has concentric circles, each of which is called a track. They are numbered starting from the outermost track, which is called track 0.
- One corresponding track on all platters of a hard drive is known as a cylinder, so cylinder 0 consists of all the track 0s on every platter.
- A cluster is the smallest amount of space reserved for one file and is made up of a specific number of sectors
- Each track is separated into sectors, with the circle divided into smaller pieces. Standard sector size is 512 bytes.
- The number of hard drive sectors per track varies, the outer track has more sectors (can hold more information) than the inner tracks.

| ![[Tracks and Cylinders.png]] | ![[Sectors.png]] | ![[Clusters and sectors.png]] | 
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
# Interface

A hard drive system must have a set of rules in order to operate, these rules specify the number of heads on the drive, what commands the drive responds to, the cables used with the drive, the number of devices supported, the number of data bits transferred at one time, and so on. These rules make up a standard called an interface that governs communication with the hard drive. There are two major hard drive interfaces:
- integrated drive electronics (IDE), also known as the AT Attachments (ATA) or Enhanced IDE (EIDE) standard
- Small Computer System Interface (SCSI)
IDE is used in home and office computers, while SCSI is used in network servers.
- Drives can also be connected externally through USB or thunderbolt ports.
Both IDE and SCSI started out as parallel architectures, this means that multiple bits are sent over multiple paths.
- Requires precise timing as transfer rates increase
- Multiple devices can attach on the same bus, parallel IDE or parallel ATA (PATA) supports only 2 devices; parallel SCSI supports more.
- When multiple devices share the same [[buses|bus]], they have to wait their turn to access the [[buses|bus]] and there are configuration issues with which to contend with.
In modern times, the trend is toward serial architectures. The ATA serial device is known as a serial ATA (SATA) devices, and the SCSI serial device is known as a Serial Attached SCSI (SAS) device.
- A serial architecture is a point-to-point [[buses|bus]] where each device has a single connection back to the controller.
- Bits are sent one at a time over a single link.
- It scales easier and configuration is much easier.
- SATA is being replaced by M.2 for [[SSD]]s allowing faster speeds and smaller drives.