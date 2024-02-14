
##     Explain the levels of abstraction in AWS to someone without a technical background.
1. The instance (virtual machine) abstraction
> At this level, a user is simulating (virtualize) a piece of hardware. The actual hardware is controlled by AWS. In this simulation a user is able to create servers, control storage and network and other configurations that present in a physical machine. 
2. The container abstraction
> Essentially this is just a box of "stuff" that has been provisioned to exist independently on the AWS infrastructure. All the components such as libraries, frameworks and other dependancies are all contained inside the box.
3. The function abstraction
> A function can be how things work or how things are related. If you have a windows server then you have the responsibility to make sure that it funcitons correctly. This includes any maintanace or upgrade needs. At the function abstraction, AWS provides an enviroment to run a single function. This single function will manage all the funtions that exist within a certain enviroment. A user will no longer need to track or any aspect of the physical enviroment as this is all handled by AWS.
4. The bare metal abstraction
> Having bare metal abstraction
5. The full container abstraction
##     What are the control plane and data plane responsible for in container abstraction?
##     Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
