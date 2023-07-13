## **What is HPC ?**
HPC is technology that uses clusters of powerful processors, working in parallel, to process massive multi-dimensional datasets (big data) and solve complex problems at extremely high speeds. HPC systems typically perform at speeds more than one million times faster than the fastest commodity desktop, laptop or server systems. Visit this [link]((https://www.youtube.com/watch?v=tGIobcyKViI)) to know more about HPC.

## **HPC on IBM Cloud**
Discover Hybrid Cloud HPC solutions from IBM to capably meet today’s business needs. IBM offers a complete portfolio of integrated high-performance computing (HPC) solutions for hybrid cloud, which give you the flexibility to manage compute-intensive workloads on premises and/or in the cloud. With IBM solutions for HPC, you can realize faster time to value and optimize performance—while lowering costs associated with compute-intensive calculations, simulation modeling and regulatory requirements.

#### **HPC Overview :**

- **HPC on IBM Cloud** - https://yourlearning.ibm.com/activity/IEC-10116010

- https://www.ibm.com/topics/hpc - Read the first 7 sections

- **HPC: Scaling MPI** - https://yourlearning.ibm.com/activity/IEC-10199817

- **HPC FSS Pattern and AI & Foundational Models** - https://yourlearning.ibm.com/activity/IEC-10302824

- **HPC101** - https://ibm.seismic.com/Link/Content/DC23DQqbPJTRm8FCTDFFPbPW9qVP

- **Introduction to HPC (first 7 slides)** - https://ibm.ent.box.com/s/ocz7mqx09vqw1lc0vuajpr1ebvke1w9b

## **HPC Solutions**

### **HPC workload schedulers**

- [****IBM Spectrum LSF****](#IBM-Spectrum-LSF)

    IBM Spectrum LSF allows you to deploy high-performance computing (HPC) clusters by using IBM Spectrum LSF as HPC scheduling software. This offering uses open source Terraform-based automation to provision and configure IBM Cloud resources. With simple steps to define configuration properties and use automated deployment, you can build your own HPC clusters in minutes. IBM Spectrum LSF also enables configuration for auto-scaling, so IBM Spectrum LSF clusters can automatically add and remove worker nodes based on workload specifications. This allows you to take full advantage of consumption-based pricing and pay for cloud resources only when they are needed.


    **HPC Spectrum LSF Training** - https://ibm.ent.box.com/file/1052400772898

    **IBM Spectrum LSF Level 2** - https://yourlearning.ibm.com/activity/PLAN-33A814E0EF25

    **Spectrum LSF level 3 (for tech sellers)** - https://yourlearning.ibm.com/activity/PLAN-71090C52DB6C

    **Spectrum LSF Dev KT sessions** - https://ibm.ent.box.com/folder/190881598214


- [****IBM Spectrum Symphony****](#IBM-Spectrum-Symphony)

    IBM Spectrum Symphony allows you to deploy high-performance computing (HPC) clusters that use IBM Spectrum Symphony as the HPC scheduling software. This offering uses open source Terraform-based automation to provision and configure IBM Cloud resources. With simple steps to define configuration properties and use automated deployment, you can build your own HPC cluster in minutes. IBM Spectrum Symphony also supports auto-scaling for certain cluster configurations, so worker nodes can be automatically added and removed from a cluster based on workload requirements. This allows you to take full advantage of consumption-based pricing and pay for cloud resources only when they are needed. In addition, this offering supports use of IBM Spectrum Scale for applications requiring a high-performance file system for sharing of data.

    **HPC on Symphony Training** - https://ibm.ent.box.com/folder/148582267055?s=fllcjn6dc66xf4ihws5hp2pq6wpjlr6q

    **Spectrum Symphony level 2** - https://yourlearning.ibm.com/activity/PLAN-81A382B8872D

- [****Slurm on IBM Cloud****](#Slurm-on-IBM-Cloud)

    Slurm on IBM Cloud enables customers to deploy HPC clusters on IBM Cloud infrastructure that use the Slurm Workload Manager as a scheduling software. The deployment is performed by using Terraform and IBM Cloud Schematics as automation frameworks.

- [****Red Hat OpenShift for HPC****](#Red-Hat-OpenShift-for-HPC)

    Red Hat® OpenShift® for HPC enables you to deploy Red Hat OpenShift clusters on IBM Cloud® infrastructure for running HPC workloads. The deployment is performed by using Terraform and IBM Cloud Schematics as automation frameworks. 


### **HPC storage**

- [****IBM Spectrum Scale****](#IBM-Spectrum-Scale)

    IBM Spectrum Scale is a high performance, highly available, clustered file system and associated management software, available on a variety of platforms. IBM Spectrum Scale can scale in several dimensions, including performance (bandwidth and IOPS), capacity and number of nodes* (instances) that can mount the file system. IBM Spectrum Scale addresses the needs of applications whose performance (or performance-to-capacity ratio) demands cannot be met by traditional scale-up storage systems; and IBM Spectrum Scale is therefore deployed for many I/O-demanding enterprise applications that require high performance or scale. IBM Spectrum Scale provides various configuration options, access methods (including traditional POSIX-based file access), and many features such as snapshots, compression, and encryption. Note that IBM Spectrum Scale is not itself an application in the traditional sense, but instead provides the storage infrastructure for applications.

    **HPC Spectrum Scale** - https://ibm.ent.box.com/folder/162189585659?s=6m9d3vyg8mywajcf73m1qyvuej8i9bmt

    **Spectrum Scale on IBM Cloud PREVAIL 2022 conference video presentation** - https://ibm.ent.box.com/file/1027718276009?s=x371ofmh108i46r3oue4e1rdf3eldyp7Spectrum 

    **Scale on IBM Cloud PREVAIL 2022 conference slides** - https://ibm.ent.box.com/file/1027724333222?s=qmfh2fgyi62xp842tdtzaxitgw82vntg



## **Team Members**
### Dev Team Members
| Name              | Email                   | Phone          | Country |
|-------------------|-------------------------|----------------|---------|
| Anand Reddy       | Anand.Reddy7@ibm.com    | +91-9113849443 | India   |
| David             | janesmith@example.com   | (987) 654-3210 | US      | 

### QE Team Members
| Name              | Email                   | Phone          | Country |
|-------------------|-------------------------|----------------|---------|
| Anand Reddy       | Anand.Reddy7@ibm.com    | +91-9113849443 | India   |
| David             | janesmith@example.com   | (987) 654-3210 | US      | 

### Performence Team Members
| Name              | Email                   | Phone          | Country |
|-------------------|-------------------------|----------------|---------|
| Anand Reddy       | Anand.Reddy7@ibm.com    | +91-9113849443 | India   |
| David             | janesmith@example.com   | (987) 654-3210 | US      | 

## **SetUp Dev System**

Install pre-required softwares on MAC laptop.

- [Home Brew](https://ourcodeworld.com/articles/read/1392/how-to-install-and-use-homebrew-in-macos-big-sur) 
- [Visual Studio](https://code.visualstudio.com/download)
- [Terraform](https://formulae.brew.sh/formula/terraform)
- [TfSwitch](https://tfswitch.warrensbox.com/Install/)
- [Git](https://git-scm.com/download/mac)
- [Python](https://docs.python-guide.org/starting/install3/osx/)


Install IBM Cloud CLI and required plugins
```sh
curl -fsSL https://clis.cloud.ibm.com/install/osx | sh
ibmcloud plugin install vpc-infrastructure
```

