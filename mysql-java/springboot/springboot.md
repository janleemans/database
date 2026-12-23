# Run Spring Boot in Kubernetes

## Introduction

In this lab, we include run the same Java code to get data from MySQL in Spring Boot. Then run this program in Kubernetes.

Estimated Time: 20 minutes

### About Spring Boot
Spring Boot is a simple framework to run Java programs that includes a Webserver.

It is a production-grade Spring-based Applications that you can "just run". It is preconfigured with the Spring team's "opinionated view" of the best configuration and use of the Spring platform and third-party libraries so you can get started with minimum fuss. 

### Objectives

In this lab, you will:
* Create a Spring Boot program
* Upload the container to the Kubernetes Registry
* Run the Java container in OKE
* Configure secret and configMap to remove hardcoded value from the program

### Prerequisites

This lab assumes you have:
* Followed the previous labs

## Task 1: Environment variables

First, let's finish the Kubernetes setup.

Edit the file bin/env.sh to match your Oracle Cloud connection details.

```bash
<copy>cd oke_mysql_java_101/bin
cp env.sh.example env.sh
vi env.sh
</copy>
```

```bash
OCI_REGION=fra.ocir.io
OCI_NAMESPACE=frabcdefghjij
OCI_EMAIL=<your email>
OCI_USERNAME=<your.username>
OCI_TOKEN=<your token>
```

OCI_REGION:

- you can see the name of your region on the top of the OCI Console.  Use [this list](https://docs.oracle.com/en-us/iaas/Content/Registry/Concepts/registryprerequisites.htm) to find the name of the corresponding OCIR server.  For example for Frankfurt: **fra.ocir.io** (do not include the full address http://)

OCI_NAMESPACE:

- In the top-right corner of the Console, open the Profile menu Profile menu icon, and then select *Tenancy: your tenancy name*
- Scroll down and locate the *Object storage namespace* parameter

OCI_USERNAME:

* In the top-right corner of the Console, open the Profile menu Profile menu icon, and then select User settings (or My Profile or your account name) to view the *Username*.  Often this is your email address.

OCI_TOKEN:

* In the top-right corner of the Console, open the Profile menu Profile menu icon, and then select User settings (or My Profile or your account name) to view the details.
* On the Tokens and keys tab, go to the Auth Tokens section and select Generate token.
* Enter a friendly description for the auth token. Avoid entering confidential information.
* Select Generate token. The new auth token is displayed.
* Copy the auth token immediately to a secure location from where you can retrieve it later, because you won't see the auth token again in the Console.
* Close the Generate token dialog.

When all the environment variables are set, create the registry secret to allow Kubernetes to pull the image from the container registry

```
<copy>./create_registy_secret.sh
</copy>
```

## Task 2: Spring Boot - Hardcoded values

In this demo, the DB details are hardcoded.

1. If you are running MySQL in Kubernetes, you will use the Kubernetes service name for MySQL ( named simply "mysql" in the sample above)
2. If you are running MySQL database service, you will use the Private IP of MySQL

To modify them:

```bash
<copy>cd oke_mysql_java_101/demo2/v1
vi src/main/java/com/mysql/web/basic/BasicController.java
</copy>
````

Replace

```txt
private String DB_URL = "jdbc:mysql://10.1.1.237/db1?user=root&password=Welcome___1";
```

By

1. MySQL in Kubernetes:

```txt
private String DB_URL = "jdbc:mysql://mysql/db1?user=root&password=Welcome___1";
```

2. MySQL as a service:

```txt
private String DB_URL = "jdbc:mysql://&lt;mysql ip address&gt;/db1?user=root&password=Welcome___1";
```

Then we need also to change the kubernetes yaml file:

```bash
<copy>vi webquerydb1.yaml
</copy>
```

Replace

```txt
        image: fra.ocir.io/fr03kzmuvhtf/marc/webquerydb:v1
```

with the same value used in the environment variables above

```txt
        image: &lt;OCI_REGION&gt;/&lt;OCI_NAMESPACE&gt;/marc/webquerydb:v1
```

## Task 3: Spring Boot - Build and run

Then build the docker image, push it to the registry and run it,

```bash
<copy>bin/build.sh
bin/push.sh
kubectl apply -f webquerydb1.yaml 
kubectl get pods | grep webquerydb
kubectl get service webquerydb-service
</copy>
```

```bash
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP       PORT(S)        AGE
webquerydb-service   LoadBalancer   10.96.105.230   123.123.123.123   80:32114/TCP   18d
```

Here you will get the EXTERNAL-IP of the service. Then use it to test

```bash
<copy>curl http://123.123.123.123/query
</copy>
```

You will see

```bash
1:DOLPHIN
2:TIGER
3:PENGUIN
4:LION
```

## Task 4: Spring Boot - configMap and secrets

In this demo, the DB details are stored in Kubernetes configMap or secrets.

```bash
<copy>cd ../v2
cat bin/config.sh
</copy>
```

```bash
<copy>kubectl create secret generic db-secret --from-literal=username=root --from-literal=password=Welcome___1
kubectl apply -f webquerydb-cfg.yaml
</copy>
```

We need to do the same change than above. Replace with your address MySQL IP or Kubernetes service name.

```bash
<copy>vi webquerydb-cfg.yaml
</copy>
```

replace:

```txt
      "webquerydb.db.url": "jdbc:mysql://10.1.1.237/db1"
````

by:

- for MySql on OKE:

```txt
      "webquerydb.db.url": "jdbc:mysql://mysql/db1"
```

- for MySql as a service:

```
     "webquerydb.db.url": "jdbc:mysql://&lt;mysql ip address&gt;/db1"
```

Then we need also to change the kubernetes yaml file 

```bash
<copy>vi webquerydb2.yaml
</copy>
```

Replace

```txt
        image: fra.ocir.io/fr03kzmuvhtf/marc/webquerydb:v2
```

with the same value used in the environment variables above

```txt
        image: &lt;OCI_REGION&gt;/&lt;OCI_NAMESPACE&gt;/marc/webquerydb:v2
```

Then rebuild the program, docker image and deploy it in Kubernetes

```bash
<copy>bin/config.sh
bin/build.sh
bin/push.sh
kubectl apply -f webquerydb2.yaml
</copy>
```

Same EXTERNAL IP than above

```bash
<copy>curl http://123.123.123.123/query
</copy>
```

You will see

```bash
1:DOLPHIN 2:TIGER 3:PENGUIN 4:LION
```

If you reach this point, CONGRATULATION !! You have a MySQL database, a Spring Boot application in Java running in Kubernetes using configMap and secrets.

## Known issues

#### demo 2 v1 or v2 compilation fails

```
Caused by: java.lang.IllegalArgumentException: invalid target release: 11
    at com.sun.tools.javac.main.OptionHelper$GrumpyHelper.error (OptionHelper.java:103)
    at com.sun.tools.javac.main.Option$12.process (Option.java:216)
    at com.sun.tools.javac.api.JavacTool.processOptions (JavacTool.java:217)
    at com.sun.tools.javac.api.JavacTool.getTask (JavacTool.java:156)
    at com.sun.tools.javac.api.JavacTool.getTask (JavacTool.java:107)
```

- Cause: you are using JDK8. 
- WA: edit pom.xml 
  - OLD: <java.version>11</java.version>  
  - NEW: <java.version>8</java.version>

## Tricks

### Connect to MySQL Database System from kubectl

Connect to it through a kubernetes mysql-client
```
<copy>kubectl run -it --rm --image=mysql --restart=Never mysql-client -- mysql -h10.1.1.237 -uroot -pWelcome___1
# Press enter to see the prompt
exit
</copy>
```

### Forward the port of MySQL Database System to localhost

Do not forget to change your IP address
```
<copy>
kubectl run --restart=Never --image=alpine/socat mysql-jump-server -- -d -d tcp-listen:3306,fork,reuseaddr tcp-connect:10.1.1.237:3306
kubectl wait --for=condition=Ready pod/mysql-jump-server
kubectl port-forward pod/mysql-jump-server 3306:3306 &
mysql -h127.0.0.1 -uroot -pWelcome___1
exit
</copy> 
```

## Acknowledgements
* Marc Gueury - Application Development EMEA
* Stuart Davey - MySQL EMEA
* Mario Beck - MySQL EMEA
* Olivier Dasini - MySQL EMEA
* Last Updated - Feb 2022
