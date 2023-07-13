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

### [**HPC workload schedulers**](https://github.com/lazy-anand/python-login-page/wiki/HPC-workload-schedulers)

### **HPC storage**

- [****IBM Spectrum Scale****](#IBM-Spectrum-Scale)

    IBM Spectrum Scale is a high performance, highly available, clustered file system and associated management software, available on a variety of platforms. IBM Spectrum Scale can scale in several dimensions, including performance (bandwidth and IOPS), capacity and number of nodes* (instances) that can mount the file system. IBM Spectrum Scale addresses the needs of applications whose performance (or performance-to-capacity ratio) demands cannot be met by traditional scale-up storage systems; and IBM Spectrum Scale is therefore deployed for many I/O-demanding enterprise applications that require high performance or scale. IBM Spectrum Scale provides various configuration options, access methods (including traditional POSIX-based file access), and many features such as snapshots, compression, and encryption. Note that IBM Spectrum Scale is not itself an application in the traditional sense, but instead provides the storage infrastructure for applications.

    **HPC Spectrum Scale** - https://ibm.ent.box.com/folder/162189585659?s=6m9d3vyg8mywajcf73m1qyvuej8i9bmt

    **Spectrum Scale on IBM Cloud PREVAIL 2022 conference video presentation** - https://ibm.ent.box.com/file/1027718276009?s=x371ofmh108i46r3oue4e1rdf3eldyp7Spectrum 

    **Scale on IBM Cloud PREVAIL 2022 conference slides** - https://ibm.ent.box.com/file/1027724333222?s=qmfh2fgyi62xp842tdtzaxitgw82vntg



## [**Team Members**](https://github.com/lazy-anand/python-login-page/wiki/Team-Members)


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

