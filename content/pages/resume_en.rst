.. SPDX-FileCopyrightText: 2021-2026 Dominik Wombacher <dominik@wombacher.cc>
..
.. SPDX-License-Identifier: CC-BY-SA-4.0

Resume: Dominik Wombacher
#########################

:date: 2021-02-19
:modified: 2026-11-18
:description: Resume of Dominik Wombacher
:slug: resume
:author: Dominik Wombacher
:lang: en
:transid: resume
:status: published

.. class:: no-pdf

`Download my Resume as PDF <https://dominik.wombacher.cc/pdf/resume.pdf>`_.

.. class:: no-pdf

----

.. contents::
	:local:
	:depth: 1
	:class: no-pdf

.. class:: no-pdf

----

Summary
=======

**I'm a Solutions Architect and engineer focused on cloud and AI, with
20+ years of experience in IT.** I design and build solutions, working
directly with customers and engineering teams.

**I know cloud from the vendor side and from hands-on work.** At
**AWS** I was Sr. Partner Solutions Architect for SUSE and Red Hat. I ran
architecture reviews and workshops for customers and partners. I build
with IaC, Kubernetes, **Go** and **Python**. At SUSE I built an
HA Rancher reference architecture on IONOS Cloud with
**OpenTofu/Terraform**. I'm the original author of a **Kubernetes
operator** for AWS AI chips on OpenShift.

**AI has been part of my daily work for over two years.** I build workflows
around **AI coding agents** with project rules, skills and separate agents
for tests and implementation. At Hetzner Cloud I built
**AI code reviews** in GitLab CI as a blueprint for other teams. I measure
the quality of such workflows with **LLM evaluations**.

**I lead teams and take ownership.** At NTT I led **~15 engineers** in
Germany and Czech Republic. I owned **1000+ Linux systems**, the datacenter
infrastructure in two locations and its budget. I moved the team toward
automation and grew its skills to bring externally bought services in-house.
At Hetzner Cloud I proposed and built a modernized fork of an end-of-life
application my team relies on.

**I believe in open source and in sharing knowledge.** I gave **10+ talks**
at conferences like SUSECON and Red Hat Summit Connect and in webinars.
I create reusable workshops, demos and blog posts. I'm the original
author of two AWS Labs projects and packaged AWS tools for Fedora and EPEL.
I contribute upstream and maintained Fedora's former git forge for almost
three years. Selected open source work, talks and blog posts with links
follow later in the resume.

Key Skills
==========

- **AI:** Agentic AI, AI coding agents (Claude Code),
  AI code review, LLM evaluations (promptfoo), MCP, RAG
- **Cloud & Containers:** AWS, Azure, Kubernetes, EKS, ECS, OpenShift,
  Rancher, Helm, Docker, Podman
- **IaC & CI/CD:** OpenTofu/Terraform, CloudFormation, CDK, Ansible,
  GitHub Actions, GitLab CI/CD, Flux
- **Programming:** Go, Python, Ruby on Rails, TypeScript, Bash
- **Observability:** Grafana, Prometheus, OpenTelemetry
- **Linux:** SLES, RHEL, Debian, Ubuntu, Rocky Linux, Alma Linux,
  OpenSUSE, FreeBSD
- **Architecture & Delivery:** Solution architecture, Workshops,
  Public speaking, Technical writing
- **Languages:** English (fluent), German (native)

Key Certifications
==================

AWS Solutions Architect Professional, AWS DevOps Engineer Professional,
AWS AI Practitioner, CKA, CKAD, CKS, Red Hat Certified Engineer (RHCE),
Microsoft Azure Administrator. Full list at the end of the resume.

Career Overview
===============

- **Sr. Software Developer / Site Reliability Engineer (SRE)** | Hetzner Cloud | *May 2026 - Present*
- **Career break (Full-time parenting)** | *Mar 2026 - Apr 2026*
- **Solution Architect** | SUSE | *Nov 2025 - Feb 2026*
- **Sr. Partner Solutions Architect** | Amazon Web Services (AWS) | *Oct 2022 - Oct 2025*
- **Principal Engineer & Head of Infrastructure Operations** | NTT | *Aug 2020 - Sep 2022*
- **Lead Engineer Operations** | NTT | *Mar 2019 - Jul 2020*
- **Owner / Self-employed** | Wombacher.IT | *Jan 2007 - Mar 2019*

Contact
=======

**Address:** Sonnenblick 34, 36251 Bad Hersfeld, Germany |
**Website:** https://dominik.wombacher.cc

**Email:** dominik@wombacher.cc |
**LinkedIn:** `dominik-wombacher <https://www.linkedin.com/in/dominik-wombacher/>`_ |
**GitHub:** `wombelix <https://github.com/wombelix>`_

.. raw:: pdf

  PageBreak laterPages

Professional Experience
=======================

Sr. Software Developer / Site Reliability Engineer (SRE) | Hetzner Cloud
------------------------------------------------------------------------

May 2026 - Present | Remote | Permanent | Cloud Computing

**Highlights:**

- Built AI merge request reviews as a reusable GitLab CI
  template. The first use case checks that the OpenTofu/Terraform plan
  matches the change and flags unrelated changes or deletions
- Replaced manual test scripts for the AI review with promptfoo LLM
  evaluations. The first baseline passed only ~30%. Added more cases for
  wider coverage and improved the review until over 95% passed. Used the
  evaluations to choose GLM-5.3-Flash with low effort over Qwen
- Forked and modernized an end-of-life Rails admin application: removed
  5000+ lines of unused code, upgraded dependencies, applied security fixes,
  raised test coverage from 40% to ~75%
- Set up Claude Code for the modernization with project rules, skills and
  sub-agents that separate test writing from implementation
- Improved the central CI templates and image builds used by dozens of
  repositories. Added shared pre-commit hooks with a CI step, so local and
  pipeline checks stay the same
- Extended the incident automation so each event can trigger its own
  actions, for example label and evacuate a host on a missing DIMM. The
  reference implementation enables many new automated remediations
- Drafted the architecture for an inventory service with a caching layer
  to replace a static Ansible inventory and two in-house services

**Technologies:** AI: Claude Code, promptfoo, GLM | Languages: Go, Ruby on Rails, Python |
Tools: GitLab CI/CD, Flux, Kubernetes, Ansible, gRPC |
Observability: Prometheus, Grafana, OpenTelemetry, Jaeger

Solution Architect | SUSE
-------------------------

Nov 2025 - Feb 2026 | Remote | Permanent | Enterprise Linux & Cloud Native Solutions

**Highlights:**

- Designed a reference architecture for high-availability Rancher on IONOS Cloud,
  automated with OpenTofu/Terraform and published on the SUSE blog
- Worked with DACH region customers and partners as part of account teams
- Developed VM Import UI feature for Harvester using TypeScript/Vue.js and contributed
  it upstream to harvester-ui-extension project

**Technologies:** Kubernetes: RKE2, K3s, Rancher | SUSE: Security (NeuVector),
Virtualization (Harvester), SLES | Tools: OpenTofu, Terraform, Helm |
Languages: TypeScript, Vue.js | Cloud: IONOS

Sr. Partner Solutions Architect | Amazon Web Services (AWS)
-----------------------------------------------------------

Oct 2022 - Oct 2025 | Remote | Permanent | Cloud Computing

**Highlights:**

- Collaborated globally with SUSE and Red Hat on co-sell activities and joint customer
  opportunities alongside AWS account teams and partner field teams
- Supported customers through architecture reviews, workshops, and hands-on troubleshooting
- Built reusable workshop content and reference architectures for AWS and partner field teams
- Engaged with AWS product teams to share customer feedback and partner requirements
- Built CI/CD for AWS Neuron kernel module images on OpenShift
  and the Neuron Operator in Go
- Wrote Fluent Bit output plugin in Go for AWS CloudTrail Data Service
- Built infrastructure automation with AWS CloudFormation, AWS CDK and OpenTofu/Terraform
- Presented at SUSECON, openSUSE Conference, Red Hat Summit Connect and KubeCon booths

**Technologies:** AWS: EC2, EBS, EFS, ALB, NLB, EKS, ECS, ROSA, CloudFormation, Lambda, API Gateway,
IAM, Route 53, VPC, Neuron, CDK, SDK | Kubernetes: OpenShift, K3s, RKE2, Rancher |
SUSE: Security (NeuVector), Manager/Uyuni, SLES 12/15 | Linux: RHEL 7-10, openSUSE |
Tools: GitLab, Ansible/AWX, Terraform/OpenTofu | Languages: Go, Python, TypeScript, Bash

.. raw:: pdf

  PageBreak

Principal Engineer & Head of Infrastructure Operations | NTT Germany AG & Co. KG
--------------------------------------------------------------------------------

Aug 2020 - Sep 2022 | Remote | Permanent | Business Unit: MAN | Network & IT Services

**Highlights:**

- Led ~15 engineers in Germany and Czech Republic: 5 direct L2/L3, 10 dotted-line L1
- Built automation solutions in Python, Ansible, and Java for provisioning and reporting
- Drove engineering culture shift toward automation and mentored engineers on best practices
- Collaborated with global delivery units on process optimization and standardization
- Lowered costs and response times by upskilling the team to insource externally bought services
- Owned 1000+ Linux systems, the datacenter infrastructure in two locations and its budget. Escalation contact for critical incidents

**Technologies:** Virtualization: VMware vSphere | Storage: NetApp (ONTAP 9 - FAS/AFF/Metro Cluster) |
Networking: Cisco (UCS, Nexus, ASR, ASA), F5 Big-IP LTM, BGP/HSRP/LACP/IPSec |
Linux: SLES 12/15, RHEL 7/8, Oracle Linux 7/8, openSUSE |
Management: SUSE Manager/Uyuni, Red Hat Satellite, AWX, Ansible |
DevOps: Gitea, Jenkins, Docker, Kubernetes | Monitoring: Observium, Grafana |
Security: CyberArk, Cisco ISE | SAP: HANA TDI |
Languages: Python, Bash

Lead Engineer Operations | NTT Germany AG & Co. KG (formerly Dimension Data)
----------------------------------------------------------------------------

Mar 2019 - Jul 2020 | Bad Homburg, Hybrid | Permanent | Business Unit: MAN | Network & IT Services

**Highlights:**

- Built Universal API in Python as standardized wrapper across internal services
- Developed patches and debugging solutions to stabilize large-scale SUSE Manager environment
- Created web applications and CLI tools for automation and self-service workflows
- Led troubleshooting and root cause analysis for complex infrastructure issues
- Implemented configuration management and deployment automation using Ansible and Python
- Provided 24/7 on-call support and emergency response for critical systems

**Technologies:** Virtualization: VMware vSphere | Storage: NetApp (ONTAP 9 - FAS/AFF/Metro Cluster, SnapManager) |
Networking: Cisco (UCS, Nexus, Catalyst, MDS, ASR, ASA), F5 Big-IP LTM, BGP/HSRP/LACP/IPSec |
Linux: SLES 12/15, RHEL 7, Oracle Linux 7 | Windows: Server 2012 R2/2016 |
Management: SUSE Manager/Uyuni, Red Hat Satellite, Ansible | CI/CD: Jenkins |
Monitoring: Observium, Grafana | Backup: Commvault | Security: CyberArk, Cisco ISE,
Active Directory | SAP: HANA TDI | Languages: Python, Bash, PowerShell

Owner / Self-employed | Wombacher.IT
------------------------------------

Jan 2007 - Mar 2019 | Self-employed | Sector: various

**Focus:**

2nd / 3rd Level Support, ITIL / Operations, DevOps / Software Engineering,
Virtualization / Storage, Datacenter / Hosting, IT Outsourcing, On-site Support,
Consulting, Project Management, People Management

System Administrator | IT-Service M+W Grossostheim GmbH
-------------------------------------------------------

Jul 2006 - Jul 2007 | Grossostheim | IT & Telecommunication

Apprenticeship - IT Specialist, System Integration | IT-Service M+W Grossostheim GmbH
-------------------------------------------------------------------------------------

Aug 2003 - Jul 2006 | Grossostheim | IT & Telecommunication

Support Engineer | Prosol Spraytechnik GmbH
-------------------------------------------

Jan 2002 - Jul 2003 | Kleinostheim | Aerosol manufacturing

.. raw:: pdf

  PageBreak

Open Source
===========

Extract of code contributions and projects.
My `GitHub Profile <https://github.com/wombelix>`_ provides more activity insights.

- `pagure (2022-2025) <https://forge.fedoraproject.org/apps/pagure>`_:
  Contributor and later Maintainer for
  `almost 3 years <{filename}/posts/2025/stepping-down-as-pagure-maintainer_en.rst>`_.
  Led efforts to revive the project, fixing bugs, updating
  dependencies, addressing critical CVEs and releasing new versions.

- `Packaging for Fedora, EPEL (2024-2025) <{tag}Packaging>`_:
  Maintained and contributed to AWS-related packages, adopting orphaned
  and creating new packages, backporting patches and ensuring compatibility.

- Personal platform as code: `AWS Organization <https://github.com/wombelix/infra-aws-org>`_,
  `k3s with Flux <https://github.com/wombelix/k8s-mgmt>`_ and
  `git repositories <https://github.com/wombelix/git-repo-mgmt>`_ managed with
  CloudFormation, Ansible and OpenTofu

- `AI-assisted coding setup <https://github.com/wombelix/dotfiles/tree/main/claude>`_:
  Claude Code rules, settings and MCP servers

- `params2env - AWS SSM Parameter Store to Environment variables <https://github.com/wombelix/params2env>`_

- `OpenTofu / Terraform Provider for sourcehut (sr.ht) <https://github.com/wombelix/terraform-provider-sourcehut>`_

- [Original author] `Demo: Rancher on IONOS Cloud OpenTofu / Terraform IaC <https://github.com/SUSE-Technical-Marketing/demo-rancher-on-ionos-cloud>`_

- `Harvester UI Extension <https://github.com/harvester/harvester-ui-extension>`_ (`feat: Introduce VM Import UI flow pages <https://github.com/harvester/harvester-ui-extension/pull/642>`_)

- [Original author] `Kmod with KMM for AI Chips on AWS <https://github.com/awslabs/kmod-with-kmm-for-ai-chips-on-aws>`_

- [Original author] `AWS Neuron GPU Operator for OpenShift <https://github.com/awslabs/operator-for-ai-chips-on-aws>`_

- `AWS Samples - SUSE Linux on AWS Workshop <https://github.com/aws-samples/suse-linux-on-aws-workshop>`_

- `git-remote-s3 <https://github.com/awslabs/git-remote-s3>`_ (`feat: Create and upload zip archive on git push <https://github.com/awslabs/git-remote-s3/pull/16>`_)

Public Speaking & Blogs
=======================

Extract of virtual and in-person public speaking engagements.

**Public Speaking (Virtual)**

- `SUSECON Digital 23 - SUSE ALP prototype on AWS <{filename}../posts/2023/susecon-2023-recordings-public-available-on-youtube_en.rst>`_

- NeuVector on AWS Webinar (`Recording <https://more.suse.com/rs/937-DCH-261/images/Best%20Practices%20for%20Securing%20Container%20Workloads%20with%20NeuVector%20on%20AWS%20EMEA%20Recording.mp4>`_, `Slides <https://more.suse.com/rs/937-DCH-261/images/SUSE%20Best%20Practices%20for%20Cloud%20Native%20Security%20on%20AWS%20EMEA%20Slides.pdf>`_)

- `Best Practices for Zero Trust Container Security NeuVector on AWS <https://www.brighttalk.com/webcast/11477/614686>`_

- Monthly SUSE for SAP Partner Spotlight - AWS European Sovereign Cloud - Sep 2024 (`#1 <https://attendee.gotowebinar.com/recording/8775411650533134941>`_, `#2 <https://attendee.gotowebinar.com/recording/8952529779634769921>`_)

**Public Speaking (In-Person)**

- KubeCon Europe 2023, Amsterdam Netherlands - Rancher by SUSE booth - Rancher on Amazon EKS

- `SUSECON 23, Munich Germany - Rancher integration with AWS services <{filename}../posts/2023/susecon-2023-recordings-public-available-on-youtube_en.rst>`_

- `openSUSE Conference 2023, Nuremberg Germany - openSUSE ALP prototype on AWS <{filename}../posts/2023/recordings-of-my-sessions-at-opensuse-conference-2023-are-online_en.rst>`_

- `openSUSE Conference 2023, Nuremberg Germany - Rancher integration with AWS services <{filename}../posts/2023/recordings-of-my-sessions-at-opensuse-conference-2023-are-online_en.rst>`_

- Red Hat Summit Connect 2023, Utrecht Netherlands - Red Hat OpenShift Service on AWS

- SUSECON 24, Berlin Germany - NeuVector Integration into AWS CodePipeline CI/CD Workflow

- `openSUSE Community Summit, Berlin Germany - Pagure CI integration with AWS CodePipeline <https://events.opensuse.org/conferences/CSBerlin/program/proposals/4608>`_

- `openSUSE Conference 2024, Nuremberg Germany - NeuVector Integration into AWS CodePipeline <{filename}../posts/2024/recordings-of-my-sessions-at-opensuse-conference-2024-are-online_en.rst>`_

- `openSUSE Conference 2024, Nuremberg Germany - Pagure CI integration with AWS CodePipeline <{filename}../posts/2024/recordings-of-my-sessions-at-opensuse-conference-2024-are-online_en.rst>`_

**Blogs**

Extract of published Blogs.

- `Deploy Rancher Prime on IONOS Cloud <https://www.suse.com/c/deploy-suse-rancher-prime-on-ionos-cloud/>`_

- `Send SUSE Security (NeuVector) events to AWS CloudTrail Lake <https://www.suse.com/c/send-suse-security-neuvector-events-to-aws-cloudtrail-lake/>`_

- `Protect AWS CodePipeline CI/CD workflows with SUSE Security <https://www.suse.com/c/protect-aws-codepipeline-ci-cd-workflows-with-suse-security/>`_

.. raw:: pdf

  PageBreak

Certifications
==============

`Credly Badges <https://www.credly.com/users/dominik-wombacher/badges>`_

`SUSE Badges <https://badges.suse.com/profile/dominik-wombacher/wallet>`_

:04/2025: `GitHub Foundations
          <{filename}/posts/certifications/github-foundations_en.rst>`_
:03/2025: `SUSE Certified Deployment Specialist in SUSE Multi-Linux Manager
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-suse-multi-linux-manager_en.rst>`_
:03/2025: `SUSE Certified Deployment Specialist in SUSE Edge
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-suse-edge_en.rst>`_
:10/2024: `SUSE Certified Administrator (SCA) in Longhorn 1.5 - Cloud native Storage
          <{filename}/posts/certifications/suse-certified-administrator-sca-in-longhorn-15-cloud-native-storage_en.rst>`_
:09/2024: `Red Hat Certified Specialist in Red Hat OpenShift Service on AWS (ROSA)
          <{filename}/posts/certifications/red-hat-certified-specialist-in-red-hat-openshift-service-on-aws-rosa_en.rst>`_
:08/2024: `AWS Certified AI Practitioner
          <{filename}/posts/certifications/aws-certified-ai-practitioner_en.rst>`_
:06/2024: `SUSE Certified Engineer in SLES High-Availability 15
          <{filename}/posts/certifications/suse-certified-engineer-in-sles-ha-15_en.rst>`_
:05/2024: `SUSE Certified Deployment Specialist in SLES High-Availability 15
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-sles-ha-15_en.rst>`_
:03/2024: `AWS Certified Solutions Architect Professional
          <{filename}/posts/certifications/aws-certified-solutions-architect-professional_en.rst>`_
:03/2024: `AWS DevOps Engineer Professional
          <{filename}/posts/certifications/aws-certified-devops-engineer-professional_en.rst>`_
:08/2023: `CKS: Certified Kubernetes Security Specialist
          <{filename}/posts/certifications/cks-certified-kubernetes-security-specialist_en.rst>`_
:08/2023: `CKAD: Certified Kubernetes Application Developer
          <{filename}/posts/certifications/ckad-certified-kubernetes-application-developer_en.rst>`_
:07/2023: `CKA: Certified Kubernetes Administrator
          <{filename}/posts/certifications/cka-certified-kubernetes-administrator_en.rst>`_
:07/2023: `Linux Professional Institute LPIC-2
          <{filename}/posts/certifications/linux-professional-institute-lpic-2_en.rst>`_
:06/2023: `SUSE Certified Deployment Specialist in SUSE Linux Enterprise Server 15
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-suse-linux-enterprise-server-15_en.rst>`_
:06/2023: `SUSE Certified Deployment Specialist in Rancher Manager 2.7 for Rancher Prime
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-rancher-manager-27-for-rancher-prime_en.rst>`_
:06/2023: `SUSE Certified Deployment Specialist in Rancher Kubernetes Engine 2
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-rancher-kubernetes-engine-2_en.rst>`_
:06/2023: `SUSE Certified Administrator in SUSE NeuVector 5
          <{filename}/posts/certifications/suse-certified-administrator-in-suse-neuvector-5_en.rst>`_
:06/2023: `SUSE Certified Deployment Specialist in SUSE NeuVector 5
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-suse-neuvector-5_en.rst>`_
:02/2023: `SUSE Certified Engineer in SLES for SAP Applications 15
          <{filename}/posts/certifications/suse-certified-engineer-in-sles-for-sap-applications-15_en.rst>`_
:12/2022: `AWS Certified SysOps Administrator – Associate
          <{filename}/posts/certifications/aws-certified-sysops-administrator-associate_en.rst>`_
:12/2022: `AWS Certified Developer – Associate
          <{filename}/posts/certifications/aws-certified-developer-associate_en.rst>`_
:11/2022: `AWS Certified Solutions Architect - Associate
          <{filename}/posts/certifications/aws-certified-solutions-architect-associate_en.rst>`_
:11/2022: `SUSE Support Accreditation - SUSE Rancher
          <{filename}/posts/certifications/suse-support-accreditation-suse-rancher_en.rst>`_
:11/2022: `SUSE Certified Deployment Specialist in SUSE Rancher and Kubernetes Distributions
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-suse-rancher-and-kubernetes-distributions_en.rst>`_
:11/2022: `SUSE Certified Administrator in SUSE Rancher 2.6
          <{filename}/posts/certifications/suse-certified-administratorin-suse-rancher-2-6_en.rst>`_
:09/2022: `SUSE Certified Deployment Specialist in SUSE Manager 4
          <{filename}/posts/certifications/suse-certified-deployment-specialist-in-suse-manager-4_en.rst>`_
:09/2022: `SUSE Certified Administrator (SCA) in SLES for SAP Applications 12
          <{filename}/posts/certifications/suse-certified-administrator-sca-in-sles-for-sap-applications-12_en.rst>`_
:09/2022: `SUSE Certified Administrator (SCA) in SLES High Availability 12 and 15
          <{filename}/posts/certifications/suse-certified-administrator-sca-in-suse-linux-enterprise-high-availability-12-and-15_en.rst>`_
:09/2022: `SUSE Certified Administrator (SCA) and Engineer (SCE) in Enterprise Linux 15
          <{filename}/posts/certifications/suse-certified-sca-and-sce-in-enterprise-linux-15_en.rst>`_
:08/2022: `SUSE Sales Specialist & SUSE Technical Sales Specialist in SUSE NeuVector
          <{filename}/posts/certifications/suse-neuvector-sales-and-tech-sales-certification_en.rst>`_
:07/2022: `Microsoft Certified: Azure Administrator
          <{filename}/posts/certifications/microsoft-certified-azure-administrator_en.rst>`_
:07/2022: `AWS Certified Cloud Practitioner
          <{filename}/posts/certifications/aws-certified-cloud-practitioner_en.rst>`_
:07/2022: `Microsoft Certified: Azure Fundamentals
          <{filename}/posts/certifications/microsoft-certified-azure-fundamentals_en.rst>`_
:06/2022: `SUSE Partner Support Accreditation - SUSE Linux Enterprise Server
          <{filename}/posts/certifications/suse-partner-support-accreditation-suse-linux-enterprise-server_en.rst>`_
:04/2022: `SUSE Tech Sales Specialist in SLES, SLES for SAP, SUSE Manager and Rancher
          <{filename}/posts/2022/why_i_tackled_nine_suse_sales_and_technical_sales_exams_en.rst>`_
:09/2021: `SUSE Certified Administrator in SUSE Manager 4
          <{filename}/posts/certifications/suse-certified-administrator-in-suse-manager-4_en.rst>`_
:09/2021: `Red Hat Certified Specialist in Linux Diagnostics and Troubleshooting
          <{filename}/posts/certifications/red-hat-certified-specialist-in-linux_diagnostics_and_troubleshooting_en.rst>`_
:06/2021: `Red Hat Certified Specialist in Advanced Automation: Ansible Best Practices
          <{filename}/posts/certifications/red-hat-certified-specialist-in-advanced-automation-ansible-best-practices-ansible-28-tower-35-rhel-8_en.rst>`_
:05/2021: `Red Hat Certified Engineer - Ansible 2.8 & Enterprise Linux 8
          <{filename}/posts/certifications/red-hat-certified-engineer-ansible-28-rhel-8_en.rst>`_
:05/2021: `Red Hat Certified System Administrator - Enterprise Linux 8
          <{filename}/posts/certifications/red-hat-certified-system-administrator-rhel-8_en.rst>`_
:11/2020: `SAP Certified Technology Associate - System Administration (SAP ASE)
          <{filename}/posts/certifications/sap-certified-technology-associate-system-administration-sap-ase-with-sap-netweaver-7-5_en.rst>`_
:11/2020: `SAP Certified Technology Associate - System Administration (Oracle DB)
          <{filename}/posts/certifications/sap-certified-technology-associate-system-administration-oracle-db-with-sap-netweaver-7-5_en.rst>`_
:10/2020: `NetApp Certified Storage Installation Engineer, ONTAP (NCSIE)
          <{filename}/posts/certifications/netapp-certified-storage-installation-engineer-ontap_en.rst>`_
:10/2020: `NetApp Certified Technology Associate (NCTA)
          <{filename}/posts/certifications/netapp-certified-technology-associate_en.rst>`_
:10/2020: `SAP Certified Technology Associate - System Administration (SAP Max DB)
          <{filename}/posts/certifications/sap-certified-technology-associate-system-administration-sap-max-db-with-sap-netweaver-7-5_en.rst>`_
:05/2020: `SUSE Certified Engineer (SCE) in Enterprise Linux 12
          <{filename}/posts/certifications/suse-certified-engineer-sce-in-enterprise-linux-12_en.rst>`_
:02/2020: `Understanding of Cisco Network Devices - Level 200
          <{filename}/posts/certifications/understanding-of-cisco-network-devices_en.rst>`_
:11/2019: `SAP Certified Technology Associate - System Administration (SAP HANA)
          <{filename}/posts/certifications/sap-certified-technology-associate-system-administration-sap-hana-with-sap-netweaver-7-5_en.rst>`_
:10/2019: `SAP Certified Technology Associate - OS/DB Migration for SAP NetWeaver 7.52
          <{filename}/posts/certifications/sap-certified-technology-associate-os-db-migration-for-sap-netweaver-7-52_en.rst>`_
:09/2019: `Linux Professional Institute LPIC-1
          <{filename}/posts/certifications/linux-professional-institute-lpic-1_en.rst>`_
:08/2019: `Cisco Certified Network Associate Routing and Switching (CCNA)
          <{filename}/posts/certifications/cisco-certified-network-associate-routing-and-switching-ccna-routing-and-switching_en.rst>`_
:08/2019: `SUSE Certified Administrator (SCA) in Enterprise Linux 12
          <{filename}/posts/certifications/suse-certified-administrator-sca-in-enterprise-linux-12_en.rst>`_
:06/2019: `Cisco Certified Entry Networking Technician (CCENT)
          <{filename}/posts/certifications/cisco-certified-ccna_en.rst>`_
:06/2019: `ITIL Foundation v4 Certificate in IT Service Management
          <{filename}/posts/certifications/itil-v4-foundation-certificate-in-it-service-management_en.rst>`_
:02/2019: `VMware vSphere 6.5 Foundations
          <{filename}/posts/certifications/vmware-vsphere-6-5-foundations_en.rst>`_
:01/2019: `CyberArk Certified Trustee - Level 1
          <{filename}/posts/certifications/cyberark-level-1-trustee_en.rst>`_
:12/2018: `SUSE Certified Administrator (SCA) in Systems Management / SUSE Manager 3
          <{filename}/posts/certifications/suse-certified-administrator-in-systems-management-suse-manager-3_en.rst>`_
:02/2015: Securepoint UTM Advanced Certified Engineer Platinum Level
:07/2014: `Microsoft Certified Professional (Exam 410 - Windows Server 2012)
          <{static}/certificates/Dominik_Wombacher_Microsoft_Certified_Professional_Certificate.pdf>`_
:04/2014: `Securepoint UMA Certified Engineer Gold Level
          <{static}/certificates/Dominik_Wombacher_Securepoint_UMA_Certified_Engineer_Gold_Level.pdf>`_
:02/2014: `Auerswald PBX Level 3
          <{static}/certificates/Dominik_Wombacher_Auerswald_PBX_Level_3_Certification.pdf>`_
:11/2013: `IHK Aschaffenburg Ordinance on Aptitude of Instructors (Ausbildereignungspruefung)
          <{static}/certificates/Dominik_Wombacher_IHK_Aschaffenburg_Ausbildereignungspruefung.pdf>`_
:04/2013: Microsoft Certified Technology Specialist (SBS 2011)
:10/2012: `Securepoint Certified UTM Engineer Gold Level
          <{static}/certificates/Dominik_Wombacher_Certified_UTM_Engineer_Gold_level.pdf>`_
:10/2012: `Securepoint Certified UTM Engineer Silver Level
          <{static}/certificates/Dominik_Wombacher_Securepoint_Certified_UTM_Engineer_Silver_Level.pdf>`_
:10/2012: `Securepoint UTM Network Expert Bronze Level
          <{static}/certificates/Dominik_Wombacher_Securepoint_UTM_Network_Expert_Bronze_Level.pdf>`_
:08/2009: Agfeo PBX Smart Home (WAC / EIB / KNX)
:10/2008: Agfeo PBX ISDN over IP
:08/2008: Agfeo PBX Gold Level
:06/2008: Agfeo PBX Silver Level
:04/2008: Agfeo PBX Bronze Level
