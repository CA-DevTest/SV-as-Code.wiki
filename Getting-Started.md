## Overview

CA Service Virtualization as Code (SV as Code) provides development teams with a new, lightweigh way to define virtual services and reduce time to value. SV as Code is built by developers specifically for other developers. At its core, SV as Code is a lightweight, powerful tool that brings real value through simplicity, automation, and sharing features.

SV as Code is a free tool that lets you create HTTP virtual service definitions in Java. The tool is currently available in GitHub, and will be available in the Maven repository and Eclipse Marketplace soon.

"Do more with less, and do it faster" sums up today's DevOps environment. SV as Code helps developers do just that.

## Features

SV as Code includes the following key features:

* SV as Code is built to look like a typical developer interface or IDE, and works exactly as a software engineer would expect. There is no need to figure out a new tool. The simple, fluent Java-based interface (API) lets developers virtualize HTTP traffic in just a few minutes.

* Endpoints are auto-generated, which means in-process virtualization (IPV) artifacts are created on the fly. Auto-generated endpoints eliminate the need to spend time configuring endpoints, saving time and eliminating manual work.

* SV as Code also allows developers to import and export Request/Response (RR) pairs to reuse and share virtual assets across teams. This saves time by eliminating the need to create new assets from scratch.

* SV as Code supports virtualizing both REST and SOAP services to fully cover your web service virtualization.

## Install SV as Code

CA Service Virtualization as Code is available for installation from GitHub. You can clone the project or download the code directly from the SV as Code GitHub page.

1. Access the following URL: <https://github.com/CA-DevTest/SV-as-Code>.

   This opens the SV as Code project page in GitHub.

2. Click Release.

![getting started1](https://github.com/CA-DevTest/SV-as-Code/blob/master/documentation/images/gettingstarted_image%201.jpg)



3. Download the zip file for the latest release.
   You can also clone the project by clicking Clone or download on the main page.
4. Extract the downloaded sv_as_code_<version>.zip file.
5. Add the .jar files in the lib directory as dependencies to your project classpath.
6. Add the svcode-*.jar files to your project classpath.
7. Add the following imports to your jUnit test class:

       import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.*; 
       import com.ca.svcode.engine.junit4.VirtualServerRule;

For code examples, see **Code Library** (needs github link once page is created)


> For more information, to share ideas, or to raise issues, see the CA Service Virtualization/DevTest community page at the following URL:
https://communities.ca.com/community/ca-devtest-community


