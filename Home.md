# fosspl

fosspl (pronounced fahs-pee-ell, rhyming with gloss-bee-smell) is an attempt to take the entire technological service requirements of a municipal public library system (in this case, modeling the service requirements of the [Charleston County Public Library System](https://ccpl.org), a library system with 18 branches which serves the county of Charleston, South Carolina.

**tl;dr -** _Public libraries could benefit in a lot of ways from using open-source software - from back-of-the-house operations to some patron-facing technology interactions, open-source software can broaden a patron's technology horizons while providing a lower-cost option for the library systems themselves. The open-source community also benefits from having public library systems introduce patrons to open-source software in a well-structured way, which can spur development of these projects by possibly introducing and educating contributors. _

## Rationale
My name is [alex](https://alex.toasterlogic.com). I am the [Assistant Manager of IT Services](https://www.ccpl.org/staff-salaries) for the Charleston County Public Library, and an enthusiastic advocate for public libraries and open-source software. While this project is not endorsed, approved, funded, or significantly used by the Charleston County Public Library System, the reason I'm creating fosspl is because I think that the ethos of public libraries and the open-source software movement are similar enough to each other to be mutually beneficial, and it's been my experience so far that municipal public library systems don't have sufficient technical impetus to want to move away from proprietary computing standards. This project aims to lower the technical 'entry fee' for implementing reliable open-source solutions at public libraries.

Not wanting to move away from proprietary systems is understandable, in a lot of ways - certainly, patrons will require resources which reflect their experience in the world outside the library. As long as Microsoft Excel is the dominant spreadsheet application globally, public libraries should provide access to the application itself, as well as training and other resources which show them how to use it.

It is also incumbent on public libraries, however, to ensure that patrons have access to the most consistent, truthful, and well-vetted resources available to them. Since patron needs are highly dynamic, some of the solutions they require might be best served by access to and understanding of open-source software. Open-source software is also a well-proven way for patrons who may be experiencing financial hardship to access computing in their personal lives.

This project is first concerned, as any public library should be, with the outcomes that pertain to the patron. That isn't, however, to say that this project is 'patron-centric', as this project mostly implements operations-level solutions, in a way similar to how an IT Services department at a public library would provide the technical solutions, while leaving actual specific patron interaction to librarians who primary role is patron-and-technology interaction.

That being said, providing a pleasing, robust, and, most importantly, inspiring technology product to the patron is one of the goals of this project.

This project also hopes to serve as 'documentation' for what building a robust technology stack for a public library system looks like. Even if the specific solutions aren't used, employees of a public library system may find it useful to look at the structure of the project.

## Ethos
This project exists to help apply the principles put forward by the [ALA's Library Bill of Rights](https://www.ala.org/advocacy/intfreedom/librarybill). The project will also keep all information pertaining to it and it's implementation open and transparent. I strongly believe that a public library system has a responsibility to keep all aspects of its operation completely transparent to all interested parties. This is another reason why open-source software is a great complement to the technology stack of a public library system.

## Getting started
This project has the following hypothetical scenario in mind:

A island in the middle of the ocean pops into existence with exactly all of the resources necessary to make people from all over the world want to move there. Pretty soon, the elected government of this island decides the island requires a public library system. You have been designated the Director of Technology for this library system, and now must outfit each branch of the library system with all of the technology expected of a modern library system.

Of course, this project doesn't need to be implemented as a giant monolithic beast for an entire system. You may find that there's a portion of this project that you'd like to implement by itself. I hope to make the project as modular as possible while still being 'monolithically' implementable.

The project does, however, revolve around a configuration management scheme that currently uses [Ansible](https://docs.ansible.com/).

For step-by-step 'monolithic' implementation, take a look at the links in order below:

0. The role of an IT Services Department
1. Creating the configuration management server
2. Getting networking up and running
3. Creating an employee directory
4. Setting up position control
5. Populating position control
6. Creating hardware requirements
7. Creating software requirements
8. Creating a hardware inventory
9. Procuring and installing hardware
10. Configuring and documenting hardware
11. Configuring and documenting software
12. Monitoring and reporting