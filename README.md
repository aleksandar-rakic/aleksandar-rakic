<img src="assets/banner.png" alt="Platform engineering on AWS and Kubernetes: EKS upgrades, private clusters, cloud security" width="100%">

[LinkedIn](https://www.linkedin.com/in/rakic-aleksandar) · [Kaggle](https://www.kaggle.com/aleksandarraki) · [ORCID](https://orcid.org/0009-0002-6324-8532)

I'm a platform engineer in Belgrade. I build and run Kubernetes platforms in the cloud, with the infrastructure code, delivery pipelines and security around them. My main cloud is AWS. On Azure I have done cost review and smaller changes to the infrastructure code for AKS.

The order of the steps matters in this work: some things have to be ready before an upgrade starts, or before a cluster's API goes private.

Security is part of the same job for me. I have fixed Security Hub findings in Terraform and mapped SSO groups to Kubernetes RBAC, with no standing access to production. Before platform work I was a backend engineer for about eleven years, including payment and banking systems, so I can follow a problem from the infrastructure into the application code.

I hold an MSc in Information Technologies and Cybersecurity from the University of Belgrade and am a doctoral student there, researching machine learning for network attack detection.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/aleksandar-rakic/aws-security-hub-auto-remediation"><img src="assets/security-hub.png" alt="Security Hub auto-remediation: finding, Lambda, fix and note" width="100%"></a>
<p>Fixes 16 failed Security Hub controls across an AWS Organization and writes every decision back onto the finding. Python and Terraform.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/aleksandar-rakic/eks-private-api-github-runners"><img src="assets/private-eks-api.png" alt="Private EKS API without breaking CI: runners inside the VPC connect to GitHub and to the private API" width="100%"></a>
<p>Takes the Kubernetes API off the internet and keeps CI working, with runners inside the cluster and nothing inbound opened. Terraform.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/aleksandar-rakic/wordpress-malware-persistence-case-study"><img src="assets/wordpress-malware.png" alt="WordPress malware that restored itself: index.php deleted and back again after about 15 seconds" width="100%"></a>
<p>Why the infection kept coming back and what finally stopped it, with defanged indicators and disabled samples.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/aleksandar-rakic/cyber-attack-dataset-arp-syn-ping-flood"><img src="assets/attack-dataset.png" alt="Network attack dataset split by time: capture, train then test, baseline" width="100%"></a>
<p>Version 3 of my open dataset. The old one let models score about 1.000 through leakage, so I rebuilt it.</p>
</td>
</tr>
</table>

## Research

- Detection of ARP spoofing, SYN and PING flood attacks using machine learning models. Info M, 2024. [Paper](https://infom.fon.bg.ac.rs/index.php/infom/article/view/2678)
- Detecting ransomware applying machine learning algorithms, with D. Simić. SYM-OP-IS 2024. [DOI](https://doi.org/10.24867/symopis-2024-51-024)
- Cyber Attack Dataset: ARP, SYN, PING Flood, version 3. [Kaggle](https://www.kaggle.com/datasets/aleksandarraki/cyber-attack-dataset-arp-syn-ping-flood)

## Tools

| Area | Tools |
|:--|:--|
| Cloud and Kubernetes | AWS, Azure, Kubernetes, Amazon EKS, Helm, Karpenter, Cilium |
| Infrastructure as code | Terraform, CDKTF (TypeScript) |
| Delivery | Argo CD, Flux, GitHub Actions, Actions Runner Controller |
| Security | Security Hub, GuardDuty, service control policies, IAM, Kubernetes RBAC |
| Observability | Prometheus, Grafana, Alloy, Mimir, Loki, Tempo |
| Languages | Python, TypeScript, Bash, PHP |

If you need help with a Kubernetes platform, an upgrade you keep postponing or a list of security findings, [write to me on LinkedIn](https://www.linkedin.com/in/rakic-aleksandar).
