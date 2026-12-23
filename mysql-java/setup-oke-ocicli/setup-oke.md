# Create Oracle Container Engine for Kubernetes (OKE) on Oracle Cloud Infrastructure (OCI)

## Introduction

This lab walks you through the steps how to create managed Kubernetes environment on Oracle Cloud Infrastructure.

Estimated Time: 25 minutes

### About Product/Technology

Oracle Cloud Infrastructure Container Engine for Kubernetes is a fully-managed, scalable, and highly available service that you can use to deploy your container applications to the cloud. Use the Container Engine for Kubernetes (sometimes abbreviated OKE) when your development team wants to reliably build, deploy, and manage cloud-native applications. You specify the compute resources that your applications require, and OKE provisions them on an Oracle Cloud Infrastructure in an existing OCI tenancy.

### Objectives

In this lab, you will:
* Create OKE (Oracle Kubernetes Engine) instance
* Open the OCI Cloud Shell and configure `kubectl` to interact with the Kubernetes cluster

### Prerequisites ###

You must have an [Oracle Cloud Infrastructure](https://cloud.oracle.com/en_US/cloud-infrastructure) enabled account.

This tutorial shows you the way the *Quick Start* feature creates and configures all the necessary resources for a three node Kubernetes cluster. All the nodes will be deployed in different availability domains to ensure high availability.

For more information about OKE and custom cluster deployment, see the [Oracle Container Engine](https://docs.cloud.oracle.com/iaas/Content/ContEng/Concepts/contengoverview.htm) documentation.

## Task 1: Create an OKE cluster ####

The *Quick Create* feature uses the default settings to create a *quick cluster* with new network resources as required. This approach is the fastest way to create a new cluster. If you accept all the default values, you can create a new cluster in just a few clicks. New network resources for the cluster are created automatically, along with a node pool and three worker nodes.

Before starting the OKE creation, validate the available **Cloud Shell Architecture**.  Because we will be using Cloud Shell to generate  Docker images in this lab, the same architecture is required for Cloud Shell and the Worker Nodes of the cluster.

- Open the Cloud Shell
- Click on the **Actions** button, and select **Architecture**
- Note the **Current Architecture**: this is either ARM or X86_64.  

In the Console, open the navigation menu. Go to *Developer Services* and select **Container Clusters (OKE)**.

![](images/010.clusters-1.png)

On the Cluster List page, click **Create Cluster**.

![](images/020.create.cluster-1.png)

In the Create Cluster Solution dialog, select *Quick Create* and click **Submit**.

![](images/030.quick.create-1.png)

**Quick Create** will create a new cluster with default settings, along with new network resources for the new cluster.

Specify the following configuration details on the Cluster Creation page:
- **Name**: The name of the cluster. Leave the default value.
- **Compartment**: The name of the compartment. Leave the default value.
- **Kubernetes version**: The version of Kubernetes. Leave the default value.
- **Kubernetes API endpoint**: Is the cluster hosted on a public subnet with a public IP, allowing you to access it from your PC.  Leave the default **Public Endpoint** value.
- **Node Type**: Choose Managed
- **Kubernetes Worker Nodes**: these are the worker nodes on a public or private network.  Keep the default **Private**.
- **Shape and Image**: The shape to use for each node in the node pool. The shape determines the number of CPUs and the amount of memory allocated to each node. The list shows only those shapes available in your tenancy that are supported by OKE.
Cloud Shell Architecture = **X86_64**: the default **VM.Standard.E3.Flex** is correct.
Cloud Shell Architecture = **ARM**: choose an Ampere shape, for example **VM.Standard.Ampere.Generic**
- **Number of nodes**: The number of worker nodes to create. Leave the default value, *3*
- Leave the **Advanced options** unchanged.

![](images/041.quick.details.png)
![](images/042.quick.details.png)
![](images/043.quick.details.png)
![](images/044.quick.details.png)

Click **Next** to review the details you entered for the new cluster.

On the *Review* page, click **Create Cluster** to create the new network resources and the new cluster.

![](images/050.quick.review-1.png)

You will be asked if you want to create a **Basic Cluster**. Leave the box unchecked and click **Continue**

![](images/051.quick.review.png)

You see the network resources being created for you.

![](images/060.quick.submitted-1.png)

Wait until the request to create a node pool is initiated and then click **Close**. Then the new cluster is shown on the *Cluster Details* page. When the master nodes are created the new cluster gains a green status of *Active* (it takes about 7 minutes). You may continue your labs then.

**Special Remark for Oracle Internal tenancies**

*Not applicable for Trial or Customer-owned tenancies*

If you are running your lab on an Oracle Internal tenancy you might be subject to an extra security constraint: the requirement to **only use Compute Nodes running IMDS v2.**. The standard OKE Creation wizard will generate nodes with IMDS v1, and you willl see an error in the creation of the Node Pool: "Needs Attention".  In case you hit this issue, you can update the Node Pool configuration with the following command in Cloud Shell.  Make sure to have the Node Pool OCID available as a parameter

```bash
oci ce node-pool update --node-pool-id "$node_pool_ocid" --node-metadata '{"areLegacyImdsEndpointsDisabled":"true"}'
```

After executing this command, your Node Pool will go into *Updating* state, then the compute nodes should be created correctly.

## Task 2: Configure `kubectl` (Kubernetes Cluster CLI)

Oracle Cloud Infrastructure (OCI) Cloud Shell is a web browser-based terminal, accessible from the Oracle Cloud Console. Cloud Shell provides access to a Linux shell, with a pre-authenticated Oracle Cloud Infrastructure CLI and other useful tools (*Git, kubectl, helm, OCI CLI*) to complete the operator tutorials. Cloud Shell is accessible from the Console. Your Cloud Shell will appear in the Oracle Cloud Console as a persistent frame of the Console, and will stay active as you navigate to different pages of the Console.

You will use Cloud Shell to complete this workshop.

In order for `kubectl` to find and access a Kubernetes cluster, it needs a `kubeconfig` file. This will be generated using the OCI CLI which is pre-authenticated, so there’s no setup to do before you can start using it.

Click **Quick start: Deploy sample app** on your cluster detail page. (If you moved away from that page, then open the navigation menu and under **Developer Services**, select **Clusters**. Select your cluster and go the detail page.)

![](images/081.ocishell.access.config.png)

Now click the **Access cluster** button

![](images/082.ocishell.access.config.png)


A dialog appears which offers to open Cloud Shell and contains the customized OCI command that you need to execute, to create a Kubernetes configuration file.

![](images/100.ocishell.config.dialog.launch.shell-1.png)

**First** select the **Copy** link to copy the `oci ce...` command to Cloud Shell

Now click the **Launch Cloud Shell** to open the built in console.

![](images/101.ocishell.config.dialog.launch.shell.png)

Copy the command from the clipboard (Ctrl+V or right click and copy) into the Cloud Shell and execute.

For example, the command looks like the following:
```bash
$ oci ce cluster create-kubeconfig --cluster-id ocid1.cluster.oc1.phx.aaaaaaaaaezwen..................zjwgm2tqnjvgc2dey3emnsd --file $HOME/.kube/config --region us-phoenix-1 --token-version 2.0.0
Existing Kubeconfig file found at /home/peter_nagy/.kube/config and new config merged into it
```
Now check that `kubectl` is working, for example, using the `get node` command:
```bash
<copy>kubectl get node</copy>
```
The output should be similar to the following:
```bash
NAME        STATUS   ROLES   AGE    VERSION
10.0.10.2   Ready    node    56m   v1.16.8
10.0.10.3   Ready    node    56m   v1.16.8
10.0.10.4   Ready    node    56m   v1.16.8
```
If you see the node's information, then the configuration was successful.

You can always minimize and restore the terminal size at any time using the buttons on the top right corner of the Cloud Shell.

You may now **proceed to the next lab**.

## Acknowledgements
* **Author** - Maciej Gruszka, Peter Nagy, September 2020
* **Last Updated By/Date**
