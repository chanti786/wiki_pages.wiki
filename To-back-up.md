# Backup Regarding Volumes

## Velero supports two approaches of discovering pod volumes that need to be backed up using FSB:

1. Opt-in approach: Where every pod containing a volume to be backed up using FSB must be annotated with the volume’s name. 
2. Opt-out approach: Where all pod volumes are backed up using FSB, with the ability to opt-out any volumes that should not be backed up.

The following sections provide more details on the two approaches.

# Using the opt-out approach
##  In this approach, Velero will back up all pod volumes using FSB with the exception of:
* Volumes mounting the default service account token, Kubernetes secrets, and config maps Hostpath volumes
* It is possible to exclude volumes from being backed up using the backup.velero.io/backup-volumes-excludes annotation on the pod.

## Instructions to back up using this approach are as follows:

 * Run the following command on each pod that contains volumes that should not be backed up using FSB
```

kubectl -n YOUR_POD_NAMESPACE annotate pod/YOUR_POD_NAME backup.velero.io/backup-volumes-excludes=YOUR_VOLUME_NAME_1,YOUR_VOLUME_NAME_2,...
```
* where the volume names are the names of the volumes in the pod spec.

## For example, in the following pod:
```
apiVersion: v1
kind: Pod
metadata:
  name: app1
  namespace: sample
spec:
  containers:
  - image: k8s.gcr.io/test-webserver
    name: test-webserver
    volumeMounts:
    - name: pvc1-vm
      mountPath: /volume-1
    - name: pvc2-vm
      mountPath: /volume-2
  volumes:
  - name: pvc1-vm
    persistentVolumeClaim:
      claimName: pvc1
  - name: pvc2-vm
      claimName: pvc2
```
## To exclude FSB of volume pvc1-vm, you would run:
```
 * kubectl -n sample annotate pod/app1 backup.velero.io/backup-volumes-excludes=pvc1-vm
```
# Take a Velero backup:

` velero backup create BACKUP_NAME --default-volumes-to-fs-backup OTHER_OPTIONS `

The above steps uses the opt-out approach on a per backup basis.

Alternatively, this behavior may be enabled on all velero backups running the velero install command with the --default-volumes-to-fs-backup flag. Refer [install overview] * https://velero.io/docs/v1.10/customize-installation/#default-pod-volume-backup-to-file-system-backup

When the backup completes, view information about the backups:

`* velero backup describe YOUR_BACKUP_NAME`
`*kubectl -n velero get podvolumebackups -l velero.io/backup-name=YOUR_BACKUP_NAME -o yaml`

# Using opt-in pod volume backup
1. Velero, by default, uses this approach to discover pod volumes that need to be backed up using FSB. 
2. Every pod containing a volume to be backed up using FSB must be annotated with the volume’s name using the backup.velero.io/backup-volumes annotation.

#Instructions to back up using this approach are as follows:

Run the following for each pod that contains a volume to back up:

`kubectl -n YOUR_POD_NAMESPACE annotate pod/YOUR_POD_NAME backup.velero.io/backup-volumes=YOUR_VOLUME_NAME_1,YOUR_VOLUME_NAME_2,...`

* where the volume names are the names of the volumes in the pod spec.

# For example, for the following pod:
```
apiVersion: v1
kind: Pod
metadata:
  name: sample
  namespace: foo
spec:
  containers:
  - image: k8s.gcr.io/test-webserver
    name: test-webserver
    volumeMounts:
    - name: pvc-volume
      mountPath: /volume-1
    - name: emptydir-volume
      mountPath: /volume-2
  volumes:
  - name: pvc-volume
    persistentVolumeClaim:
      claimName: test-volume-claim
  - name: emptydir-volume
    emptyDir: {}
```
You’d run:

`kubectl -n foo annotate pod/sample backup.velero.io/backup-volumes=pvc-volume,emptydir-volume`

* This annotation can also be provided in a pod template spec if you use a controller to manage your pods.

# Take a Velero backup:

`* velero backup create NAME OPTIONS..`

When the backup completes, view information about the backups:

`velero backup describe YOUR_BACKUP_NAME`
`kubectl -n velero get podvolumebackups -l velero.io/backup-name=YOUR_BACKUP_NAME -o yaml`

#To restore

*Regardless of how volumes are discovered for backup using FSB, the process of restoring remains the same.
# Restore from your Velero backup:
`velero restore create --from-backup BACKUP_NAME OPTIONS...`

When the restore completes, view information about your pod volume restores:

`velero restore describe YOUR_RESTORE_NAME`
`kubectl -n velero get podvolumerestores -l velero.io/restore-name=YOUR_RESTORE_NAME -o yaml`