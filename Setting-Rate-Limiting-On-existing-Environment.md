# What is Rate Limiting 
* Rate limiting is a technique used to control the rate at which requests or traffic are sent to a server or network. It is a form of traffic shaping that helps prevent overloading of the server or network and maintains a consistent level of service for all users.

* Setting up rate limiting by using Nginx Ingress on a Kubernetes environment can be a powerful tool for controlling traffic to your applications. Nginx is a popular web server and proxy server that can be used as an ingress controller in Kubernetes. It can be configured to limit the rate of incoming requests to your applications, which can help prevent denial of service (DoS) attacks, reduce server load, and improve application performance. In this wiki page, we will discuss how to set up rate limiting by using Nginx Ingress on a Kubernetes environment.

# Prerequisites 
* A Kubernetes cluster with Nginx Ingress installed and configured.
* Basic understanding of Kubernetes concepts and Nginx Ingress.

# Step 1: Configure Nginx Ingress to Enable Rate Limiting
The first step is to configure Nginx Ingress to enable rate limiting. This can be done by adding the following annotations to the Ingress resource (ingress file):

```
nginx.ingress.kubernetes.io/limit-connections](http://nginx.ingress.kubernetes.io/limit-connections: "10"
nginx.ingress.kubernetes.io/limit-rps](http://nginx.ingress.kubernetes.io/limit-rps: "5"
nginx.ingress.kubernetes.io/limit-rpm](http://nginx.ingress.kubernetes.io/limit-rpm: "50"
```

The above annotation will perform: 
* [nginx.ingress.kubernetes.io/limit-connections](http://nginx.ingress.kubernetes.io/limit-connections): "10": This annotation sets the maximum number of connections that can be established to the Ingress Controller per second. In this case, the limit is set to 10 connections per second.

* [nginx.ingress.kubernetes.io/limit-rps](http://nginx.ingress.kubernetes.io/limit-rps): "5": This annotation sets the maximum number of requests that can be processed by the Ingress Controller per second. In this case, the limit is set to 5 requests per second.

* [nginx.ingress.kubernetes.io/limit-rpm](http://nginx.ingress.kubernetes.io/limit-rpm): "50": This annotation sets the maximum number of requests that can be processed by the Ingress Controller per minute. In this case, the limit is set to 50 requests per minute

# Step 2: Test Rate Limiting
Once you have configured rate limiting, you can test it by sending requests to your application. If you exceed the rate limit, you should receive 503 Service Temporarily Unavailable.


# Conclusion:
Setting up rate limiting by using Nginx Ingress on a Kubernetes environment is an effective way to control traffic to your applications. It can be used to prevent DoS attacks, reduce server load, and improve application performance. By following the steps outlined in this wiki page, you can configure Nginx Ingress to enable rate limiting.



# NOTE:
* We can customise the rate limit according  to our requirements on Kubernetes environment and control the traffic flow.
* This can be done by change the values in annotation in  ingress file as per requests.

# Reference

* https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/#rate-limiting


