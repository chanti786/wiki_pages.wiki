# Introduction
This document provides instructions on setting up a Kubernetes CronJob to log messages to CloudMQTT using Python code and transferring into the Elastic search. The CronJob runs periodically to ensure the logging process is automated.

# Prerequisites:
* Docker Demon should up and running in local
* A Kubernetes cluster
* kubectl command-line tool installed and configured to connect to your Kubernetes cluster
* Basic knowledge of Kubernetes objects (e.g., CronJob)

# Step 1: Create Dockerfile
1.Create a file named Dockerfile in your project directory.

2.Open the Dockerfile in a text editor and add the following content:

```
#file-name: dockerfile
FROM ubuntu:18.04

# Run the Update
RUN apt-get update && apt-get upgrade -y
RUN apt-get install zip -y

# Install pre-reqs
RUN apt-get install -y python3
RUN apt-get install python3-pip -y
RUN pip3 install elasticsearch
RUN pip3 install paho-mqtt python-etcd
RUN apt-get update && apt-get upgrade -y

# copy script file
COPY . /home/root/ 

# switch user to give command access (for k8s cron job)
#USER root 
```
# Step 2: Create main.py and elsearch.py files in the project directory.
1. Open the main.py and add the following content.
```
# -*- coding: utf-8 -*-
from os import getenv
import time
from elsearch import ELSearch
import paho.mqtt.client as mqtt
env = getenv('env')
class RIODConsumer:
  def __init__(self, index_name):    
    self.es = ELSearch(getenv("ELASTICSEARCH_HOST"),
                       getenv("ELASTICSEARCH_RIOD_USERNAME"),
                       getenv("ELASTICSEARCH_RIOD_PASSWORD"),
                       "riod-logs").connect()    
    self.index_name = "riod-logs"    
    self.broker_address = getenv("BROKER_ADDRESS")
    self.broker_port = int(getenv("BROKER_PORT"))
    self.username = getenv("BROKER_USERNAME")
    self.password = getenv("BROKER_PASSWORD")    
  def on_connect(self, client, userdata, flags, rc):
    print("Connected with result code " + str(rc))
    # Subscribe to the topic
    client.subscribe("#")
  def on_message(self, client, userdata, msg):
    if ":" in msg.topic and "control" not in msg.topic:
      # print("-----PAYLOAD----> "+msg.topic + " " + str(msg.payload))
      doc = msg.payload
      response = self.es.index(index=self.index_name, document=doc)
      print(response)
    elif "status" in msg.topic:
      print("-----STATUS-----> " + msg.topic + " " + str(msg.payload))
    elif "version" in msg.topic:
      print("-----VERSION----> " + msg.topic + " " + str(msg.payload))
    else:
      print("Unknown Topic " + msg.topic)
  def acquire_data(self):
    # Create a MQTT client instance
    client = mqtt.Client()
    # Set MQTT client callbacks
    client.on_connect = self.on_connect
    client.on_message = self.on_message
    # Set MQTT username and password
    client.username_pw_set(self.username, self.password)
    # Connect to the MQTT broker
    client.connect(self.broker_address, self.broker_port)
    # Start the MQTT client loop
    #client.loop_forever()
    client.loop_start()
    time.sleep(60)  # Adjust the delay as needed
    client.loop_stop()  # Stop the loop
    client.disconnect()  # Disconnect from the MQTT broker    
if __name__ == '__main__':
  RIODConsumer("riod-logs").acquire_data()
```
3. Open the elastic.py and add the following content.
```
from elasticsearch import Elasticsearch

class ELSearch:
    def __init__(self, url, username, password, index_name):
        self.index_name = index_name
        self.url = url
        self.username = username
        self.password = password

    def connect(self):
        # Elasticsearch connection settings
        es = Elasticsearch(
            [self.url],
            basic_auth=(self.username, self.password),
        )
        # Test the Elasticsearch connection
        if es.ping():
            print('Connected to Elasticsearch')
        else:
            print('Unable to connect to Elasticsearch')
        return es
```
# Step 3: Create mqtt_logger_cronjob.yaml file  in the project directory.
1. Open the mqtt_logger_cronjob.yaml and add the following content.

```
apiVersion: batch/v1
kind: CronJob
metadata:
  namespace: tp-ns-dev
  name: mqtt-logger
spec:
  # Run every 1 min
  schedule: "0/1 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: mqtt-logger
              image: tpcontainerregistrydev.azurecr.io/docker/mqtt-logger-cronjob:latest
              env:
                - name: ELASTICSEARCH_HOST
                  valueFrom:
                    secretKeyRef:
                      name: mqtt-logger-cronjob-secret
                      key: es-host
                - name: ELASTICSEARCH_RIOD_USERNAME
                  valueFrom:
                    secretKeyRef:
                      name: mqtt-logger-cronjob-secret
                      key: es-user
                - name: ELASTICSEARCH_RIOD_PASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: mqtt-logger-cronjob-secret
                      key: es-password
                - name: BROKER_ADDRESS
                  valueFrom:
                    secretKeyRef:
                      name: mqtt-logger-cronjob-secret
                      key: broker-address
                - name: BROKER_PORT
                  valueFrom:
                    secretKeyRef:
                      name: mqtt-logger-cronjob-secret
                      key: broker-port
                - name: BROKER_USERNAME
                  valueFrom:
                    secretKeyRef:
                      name: mqtt-logger-cronjob-secret
                      key: username    
                - name: BROKER_PASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: mqtt-logger-cronjob-secret
                      key: password
              imagePullPolicy: Always
              args:
                - /bin/bash
                - -c
                - cd /home/root; echo 'ELASTICSEARCH_HOST="${ELASTICSEARCH_HOST}"' >> .env; echo 'ELASTICSEARCH_RIOD_USERNAME="${ELASTICSEARCH_RIOD_USERNAME}"' >> .env;echo 'ELASTICSEARCH_RIOD_PASSWORD="${ELASTICSEARCH_RIOD_PASSWORD}"' >> .env; echo 'BROKER_ADDRESS="${BROKER_ADDRESS}"' >> .env; echo 'BROKER_PORT="${BROKER_PORT}"' >> .env; echo 'BROKER_USERNAME="${BROKER_USERNAME}"' >> .env; echo 'BROKER_PASSWORD="${BROKER_PASSWORD}"' >> .env; python3 main.py;
          restartPolicy: OnFailure

```
# Step 4: Build Image locally
```
docker build -t tpcontainerregistrydev.azurecr.io/docker/mqtt-logger-cronjob:latest . 
```
# Step 5: Push the image into Azure Container Registry(ACR)
```
az acr login --name <acrname>
```
```
docker login <loginserver> -u <username> -p <password>
```
```
docker push tpcontainerregistrydev.azurecr.io/docker/mqtt-logger-cronjob:latest
```
# Step 6: Set all variables as key values pair under same kubernetes secret
```
kubectl create secret generic mqtt-logger-cronjob-secret --from-literal=es-host="$VALUE" --from-literal=es-user="$VALUE" --from-literal=es-password="$VALUE" --from-literal=broker-address="$VALUE" --from-literal=broker-port="$VALUE" --from-literal=username="$VALUE" --from-literal=password="$VALUE" 
```
# Step 7:Create cronjob
```
kubectl apply -f mqtt_logger_cronjob.yaml
```

Note:
* we have to give actual values in the above kubernetes secret command.
* If we want do this for staging or production environment, Select the required cluster and change the metadata in mqtt_logger_cronjob.yaml file 
Example: To configure cronjob in Dev environment we  have to select the tp-kube-dev cluster and in metadata selection 
"namespace: tp-ns-dev".
