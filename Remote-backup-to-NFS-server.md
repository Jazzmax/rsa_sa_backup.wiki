To copy a backup to a remote server the SA_BACKUP can be configured to mount a remote NFS directory and transfer a single TAR archive file to it. To do so the parameter BACKUP_TYPE needs to be set to “nfs” and the parameter for a remote NFS server directory should be set to NFSMOUNT and NFSDIR parameters of the configuration.

For example, the following configuration will mount the nfsserver:/backups to the local mount point /mount_point: 
````
BACKUP_TYPE=nfs
# local mount point. No backslash at the end of this. 
NFSMOUNT="/mount-point"  		
# NFS exported directory. No backslash at the end of this. 
NFSDIR="nfsserver:/backups"                       
````
Ensure that the local mount point directory exists before using it. The NFS exported directory $NFSDIR is mounted to the $NFSMOUNT at the beginning of the SA_BACKUP execution. If it is unable to mount the NFS directory then the SA_BACKUP will switch back to the local mode and the appropriate warning will be logged to syslog and the sa_backup.log file.