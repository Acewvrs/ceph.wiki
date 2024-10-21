# Understanding How ceph mgr Modules Work

## What Is Ceph?
Ceph is a software-defined distributed storage system used to securely and scalably
store data. Ceph clusters are made up of various components that all work together to
store and manage data.

## What Is ceph-mgr?
ceph-mgr is a part of Ceph that helps monitor and manage what's happening in the storage system. It runs plugins, or "modules," that can do things like collect metrics or interact with other parts of the system.

## What Is A ceph-mgr Module
A ceph-mgr module is a piece of code that you write to add new functionality to the Ceph management system. For example, a module could help monitor storage space or connect Ceph to another software system.

# Understanding Project 3

## Project 3 - Extend mgr CLI command output for disabled modules (C++)
The goal of project 3 is to extend the json output of ceph mgr module ls -f json-pretty so it displays detailed information about “enabled” and “always-on” modules to match the “disabled” module output.

### Working On MgrMonitor.cc 
This code is part of Ceph's management system and specifically deals with the "MgrMonitor," which manages the behavior of ceph-mgr modules. It interacts with other parts of Ceph to keep track of the state of these manager modules, ensuring they work together properly and are up-to-date.

###  What Does MgrMonitor.cc Do?
This program monitors and manages pieces of software (called "modules") that help control and monitor a large storage system. It ensures that one of these modules is always actively managing the system, and if one stops working, it selects another to take over. It keeps track of which modules should always be running, monitors their status, and updates the system when needed. It can enable or disable different modules based on the system's needs, and it ensures that modules communicate correctly with the main system.

### Why Extend The JSON Output?
1. **Consistency in Output:** Currently, detailed information is provided for "disabled" modules, while "enabled" and "always-on" modules may only show their names without detailed descriptions. Making the output consistent ensures that all module types are represented similarly, making it easier to understand the status of each module. When tools or scripts parse the JSON output, having consistent structure across different module types (enabled, always-on, disabled) simplifies the parsing logic. It makes automation and integration with monitoring tools more straightforward.

2. **Improving Management and Debugging:** When issues occur, having a detailed output for all module types helps in quickly identifying differences or misconfigurations. For example, knowing if an “always-on” module is running with the expected parameters or settings can help pinpoint why a particular function might not be working as expected. Detailed information can show the current settings or state of modules, which is useful for keeping track of changes and ensuring that modules are configured correctly over time.

3. **Improving User Experience:** Users of the ceph command-line interface would benefit from a richer and more complete view of what is happening with their ceph-mgr modules. A single command that provides comprehensive details reduces the need for multiple commands or extra steps.
