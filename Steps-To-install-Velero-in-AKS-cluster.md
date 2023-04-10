# Velero-In-AKS
## Velero is an open source tool that helps backup and restore Kubernetes resources.

# Requirements 
* Azure CLI should be install in local
* Kube CLI should be Install in local
* Azure Account
* AKS Cluster
* Storage Account
* Blob container 
* Velero Server should install in AKS cluster 
* Velero Client should install in local

# Initial Step
* az login

# Setup variables to creation:
```
AZURE_BACKUP_RESOURCE_GROUP= <RG-name>
AZURE_STORAGE_ACCOUNT_NAME= <SA-name>
BLOB_CONTAINER= <Container-name>
AZURE_BACKUP_SUBSCRIPTION_ID= <Subcription-ID>
```

# Set subscription
```
az account set --subscription $AZURE_BACKUP_SUBSCRIPTION_ID
```
# Resource group
```
az group create -n $AZURE_BACKUP_RESOURCE_GROUP --location WestUS
```
# storage account
```
az storage account create --name $AZURE_STORAGE_ACCOUNT_NAME --resource-group $AZURE_BACKUP_RESOURCE_GROUP --location westus --kind StorageV2 --sku Standard_LRS --encryption-services blob --https-only true --access-tier Hot
```
# Get key
```
AZURE_STORAGE_ACCOUNT_ACCESS_KEY=`az storage account keys list --account-name $AZURE_STORAGE_ACCOUNT_NAME --query "[?keyName == 'key1'].value" -o tsv`
```
# Blob container
```
az storage container create --name $BLOB_CONTAINER --public-access off --account-name $AZURE_STORAGE_ACCOUNT_NAME --account-key $AZURE_STORAGE_ACCOUNT_ACCESS_KEY
```
# Export variables
*Let's export these variables into our Velero container
##Copy and paste this to the velero container:
```
printf "export BLOB_CONTAINER=$BLOB_CONTAINER \nexport AZURE_BACKUP_RESOURCE_GROUP=$AZURE_BACKUP_RESOURCE_GROUP \nexport AZURE_STORAGE_ACCOUNT_NAME=$AZURE_STORAGE_ACCOUNT_NAME \nexport AZURE_STORAGE_ACCOUNT_ACCESS_KEY=$AZURE_STORAGE_ACCOUNT_ACCESS_KEY \nexport AZURE_BACKUP_SUBSCRIPTION_ID=$AZURE_BACKUP_SUBSCRIPTION_ID\n"
```
# Azure credential file
```
cat <<EOF > /tmp/velero_secret
AZURE_STORAGE_ACCOUNT_ACCESS_KEY=${AZURE_STORAGE_ACCOUNT_ACCESS_KEY}
AZURE_CLOUD_NAME=AzurePublicCloud
EOF
```
# Connect to AKS Cluster
## Go to Azure portal
* Open AKS
* Click on connect option
* copy the AZ commands to connect to aks cluster on terminal

``` 
az account set --subscription <AZURE_BACKUP_SUBSCRIPTION_ID>
```
```
az aks get-credentials --resource-group <Cluster-RG> --name <AKS_Cluster_Name>
```

# Velero CLI
Lets download the velero command line tool
I grabbed the v1.5.1 release using curl

You can go to the [releases](https://github.com/vmware-tanzu/velero/releases/tag/v1.5.1) page to get it
```
curl -L -o /tmp/velero.tar.gz https://github.com/vmware-tanzu/velero/releases/download/v1.5.1/velero-v1.5.1-linux-amd64.tar.gz 
tar -C /tmp -xvf /tmp/velero.tar.gz
mv /tmp/velero-v1.5.1-linux-amd64/velero /usr/local/bin/velero
chmod +x /usr/local/bin/velero
```

## for Mac os
```
brew install velero
```
velero --help

# Install Velero Server in AKS Cluster
* Run the below command, It will install velero server in AKS with provider azure, required plugins, attach the azure credential file created above, and it uses the storage account which we created earlier, finally (--dry-run -o yaml > veleroconfig.yml) indicates all the configurations will store in veleroconfig.yml  
```
velero install \
  --provider azure \
  --plugins velero/velero-plugin-for-microsoft-azure:v1.1.0 \
  --bucket $BLOB_CONTAINER \
  --use-node-agent \
  --secret-file /tmp/velero_secret \
  --backup-location-config resourceGroup=$AZURE_BACKUP_RESOURCE_GROUP,storageAccount=$AZURE_STORAGE_ACCOUNT_NAME,storageAccountKeyEnvVar=AZURE_STORAGE_ACCOUNT_ACCESS_KEY,subscriptionId=$AZURE_BACKUP_SUBSCRIPTION_ID \
  --use-volume-snapshots=false --dry-run -o yaml >veleroconfig.yml
```
* After successful  installation automatically generates the yaml file with name `veleroconfig.yml`

# Deploy velero server in to the cluster by using following command
```
kubectl create -f veleroconfig.yml
```

To check 
```
kubectl get all -n velero
```


# `Backup Using Velero`

## Follow the Below commands 

1. To Create a backup containing all resources.
```
 * velero backup create < backupname >  
```
```        
 * velero backup create --wait < backupname >
```

2. To Create a backup including only one namespace backup
```
 * velero backup create <backup name> --include-namespaces <namespace name>
```
3. Create a backup excluding the velero and default namespaces.
``` 
 * velero backup create backup2 --exclude-namespaces velero,default,example
```
4. To take backup by using selector 
```
 * velero backup create < backupname > --selector app=< appname >
```
# To Check the Backup 
```
* velero get backup 
```
 * The above command show the total backups done.

# `Restore using velero`
## Follow the below commands
1. To restore entire backup
```
 * velero restore create < --from-backup < Backupname > 
```
2. to restore defalut namepace.
```
* velero restore create default-namespace-backup --from-backup default-namespace-backup


# Important commands To Troubleshoot 

`* velero backup describe BACKUP_NAME `

`* velero backup logs BACKUP_NAME `
```
# References 
* Basic Installation : https://velero.io/docs/v1.7/basic-install/ 
* Documentation : https://velero.io/docs/v1.10/
* Regarding Volume : https://velero.io/docs/v1.10/file-system-backup/
