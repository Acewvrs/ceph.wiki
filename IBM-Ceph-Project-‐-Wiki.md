# IBM Ceph Project 3
## Project Overview
This wiki provides documentation for Project 3's IBM Ceph Project fork: Focusing on Extending the Manager (mgr) CLI command output for disabled modules. What this means is we are enhancing the JSON output of the command ceph mgr module ls -f json-pretty by providing output information for "enabled" and "always-on" modules to align or match with what is currently available for "disabled" modules.

## Introduction
The Ceph Manager (mgr) is a core component of the Ceph storage system and provides a centralized management and monitoring functions. This project extends its CLI functionality to give users more descriptive and consistent output for various modules.

(For full details on the mgr module, visit the official Ceph documentation).

## Project 3 Overview
### In Project 3, our goal is to:
Extend the output of the command ceph mgr module ls -f json-pretty.
Provide detailed information for "enabled" and "always-on" modules to match the level of detail given for "disabled" modules.
### Key Changes We Made:
JSON Output Enhancement: Modified the ceph mgr module ls -f json-pretty command to display comprehensive data for all module states.
Optimization: Improved the efficiency of module lookup by reducing redundant lookups within the same section and changing mapping convention to optimize hashing efficiency, reducing time complexity from O(log n) to O(1) in the average case for insertions and lookups.
Formatter Object Optimization: Reduced unnecessary checks for the creation of the Formatter object.
## Installation & Setup
To get started with the Ceph project and our modifications, follow these steps:

### Windows, Mac, and Linux Systems
1. Clone the repository:
git clone https://github.com/ceph/ceph.git 
cd ceph

1.1 Install Dependencies:
./install-deps.sh

1.2 Run the Build Directory Script:
./do_cmake.sh -DCMAKE_BUILD_TYPE=RelWithDebInfo

1.3 Compile the Code:
ninja vstart-base cephfs cython_cephfs cython_rbd

1.4 Run the vstart Script:
RGW=0 MDS=0 ../src/vstart.sh --debug --new -x --localhost --bluestore --without-dashboard

1.5 Check Cluster Health:
./bin/ceph -s

2. Checkout project3 branch:
git checkout project3

3. Build the project:
Look at the official Ceph build instructions for further details on building the system.

### MacOS Systems
To contribute to or test the Ceph project via test clusters, you will need to install it locally. 

*If your system cannot run Ceph, you will need to **have access to a VM**, contact either IBM or set up one yourself

## How to contribute:

Fork the Repository: Click the "Fork" button in GitHub.

Create a New Branch: Create a branch that aligns with Ceph naming convention (project3-name).

Make Changes: Develop and test changes.

Open a Pull Request: Submit a pull request for review.

Development Guidelines: Follow the Ceph coding style guidelines.

Test all changes thoroughly before submitting.

Write clear commit messages.

Git Log & History
Below is a snippet of some of the more recent commits for Project 3:

### Commit History
**Commit: 1603c40d18fef045f852707ac71ec5d22fb134a5**

Author: Camila Kulahlioglu
Date: Sun Oct 20 2024

Message:
Optimizing the module lookup results by avoiding multiple lookups within same section. Reduced redundant checks for the formatter object creation.

**Commit: 16bc621ef8fa72e3e6a909c8d394a7ff6ac7a7e5**

Author: Jun Song
Date: Sat Oct 19 2024
Message: Used a hashmap for optimal search time.

**Commit: d310a5fa4749c0002bd6c7e7b8eaeee54104bfaa**

Author: Camila Kulahlioglu
Date: Fri Oct 18 2024
Message:
Updated the MgrMonitor to use a map to update mgr CLI command output for disabled modules.
Signed off by: Camila Kulahlioglu, Jun Song, Jordan Ye.

For more information, visit the [Ceph project page](https://github.com/ceph/ceph).
