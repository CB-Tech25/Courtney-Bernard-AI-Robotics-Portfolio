# Google Compute Engine – Virtual Machines

**Course:** ITAI 3371 – Cloud Configuration & Resources for AI
**Institution:** Houston Community College
**Project Type:** Cloud Infrastructure and Virtualization

## Project Overview

This lab focused on creating, configuring, and managing virtual machines using Google Compute Engine. The objective was to understand how virtualized computing resources can be provisioned and accessed in a cloud environment.

## Technologies Used

- Google Cloud Platform (GCP)
- Google Compute Engine
- Linux
- NGINX
- Google Cloud Shell
- gcloud CLI
- SSH

## Project Approach

1. Create a virtual machine named gcelab using Google Cloud Console.
2. Connect to the virtual machine using SSH.
3. Install and configure an NGINX web server.
4. Verify web server accessibility.
5. Create a second virtual machine named gcelab2 using the gcloud CLI.

## Environment and Requirements

- Active Google Cloud project
- Compute Engine API
- Google Cloud Shell
- Appropriate resource permissions
- Linux virtual machine

## Reproduction Instructions

1. Open Google Cloud Console.
2. Navigate to Compute Engine and create a virtual machine.
3. Connect to the instance using SSH.
4. Install NGINX using the Linux package manager.
5. Verify the web server using the instance's external IP address and appropriate firewall configuration.
6. Use the gcloud CLI to provision an additional virtual machine.

The original classroom lab environment was temporary. Reproduction requires an active Google Cloud project.

## Skills Demonstrated

- Virtual machine provisioning
- Cloud infrastructure management
- Linux server configuration
- Command-line operations
- Web server deployment
- Infrastructure virtualization

## Applications in Artificial Intelligence

Virtual machines provide computing environments for developing, testing, and deploying AI applications. They allow developers to configure computing resources according to workload requirements without maintaining physical hardware.

## Lessons Learned

This assignment helped me understand how cloud computing provides access to virtualized infrastructure. I also learned how cloud resources can be created and managed through both graphical interfaces and command-line tools.

## Resources

- [Google Compute Engine](https://cloud.google.com/compute/docs)
- [Google Cloud CLI](https://cloud.google.com/sdk/docs)
- [NGINX Documentation](https://nginx.org/en/docs/)
