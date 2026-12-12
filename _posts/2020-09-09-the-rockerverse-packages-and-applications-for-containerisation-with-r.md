---
layout: post
backlink: /blog/
title: "The Rockerverse: Packages and Applications for Containerisation with R"
date: '2020-09-09 12:00:00 +0000'
author: Peter Solymos
thumbnail: /assets/images/blog/rockerverse-first-page.png
thumbnail_alt: "First page of The Rockerverse: Packages and Applications for Containerisation with R"
tags:
- Docker
- Open Source
---

Projects can be difficult to share when they depend on a particular operating system, system libraries, or software versions. Containers help by packaging an application together with the environment it needs. The Rocker Project has made this approach more accessible to R users with widely used Docker images for different workflows.

<!--truncate-->

## Mapping the Rockerverse

In *The Rockerverse*, we survey the projects built around Rocker images and the R packages that help users manage Docker images and containers from R. Together, they cover work ranging from package development and reproducible research to collaboration, cloud-based data processing, and production deployment.

This ecosystem makes containers useful at several stages of a project. A consistent image can support development and testing, help collaborators share a working environment, and provide a repeatable basis for running an application or service. The article also describes Analythium's [OpenFaaS R templates](https://github.com/analythium/openfaas-rstats-templates), which explore deploying R functions as containerized 
Function-as-a-Service (FaaS) services.

![First page of The Rockerverse: Packages and Applications for Containerisation with R]({{ '/assets/images/blog/rockerverse-first-page.png' | relative_url }})

*First page reproduced from Nüst et al. (2020), under the [Creative Commons Attribution 4.0 license](https://creativecommons.org/licenses/by/4.0/).*

## Common themes and open questions

Across the projects surveyed, three benefits appear repeatedly: **reproducible environments**, **scalability and efficiency**, and **portability across clouds**. Containers can make a workflow easier to reproduce and move, while using compute resources efficiently for different kinds of work.

The variety of tools also raises questions about how the ecosystem should evolve. The authors point to opportunities to consolidate R packages for container management, develop shared practices for containerized applications, and explore alternatives to Docker. A clearer set of conventions can make it easier for R teams to build on each other's work rather than solve the same deployment problems repeatedly.

## Read the paper

Nüst, D. et al. (2020). “The Rockerverse: Packages and Applications for Containerisation with R.” *The R Journal*, 12, 437–461. [https://doi.org/10.32614/RJ-2020-007](https://doi.org/10.32614/RJ-2020-007)

- [Read the article](https://journal.r-project.org/articles/RJ-2020-007/index.html)
- [Explore the Rocker Project](https://rocker-project.org/)
- [OpenFaaS R templates](https://github.com/analythium/openfaas-rstats-templates)
