# Velero-In-AKS
## Velero is an open source tool that helps backup and restore Kubernetes resources.

# Prerequisites
* Azure Account
* AKS Cluster
* Storage Account
* Blob container 
* Velero Server should install in AKS cluster 
* Velero Client sholud install in loacl

# Initial Step
1) Login to Portal.azure.com 
2) az login

# Setup variables to creation:
```
AZURE_BACKUP_RESOURCE_GROUP= <RG-name>
AZURE_STORAGE_ACCOUNT_NAME= <SA-name>
BLOB_CONTAINER= <Container-name>
AZURE_BACKUP_SUBSCRIPTION_ID= <Subcription-ID>
Velero_Resource_Group=<Velero>
AKS_Cluster_Name=<AKS-name>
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
go to Azure portal
* Open AKS
* Click on connect option
* copy The AZ 

``` 
az aks get-credentials --resource-group $Velero_Resource_Group --name $AKS_Cluster_Name
az aks get-credentials --resource-group velero-rg --name veleroaks

