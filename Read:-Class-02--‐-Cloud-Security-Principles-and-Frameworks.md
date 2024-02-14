
##     Explain the levels of abstraction in AWS to someone without a technical background.
1. The instance (virtual machine) abstraction
> At this level, a user is simulating (virtualize) a piece of hardware. The actual hardware is controlled by AWS. In this simulation a user is able to create servers, control storage and network and other configurations that present in a physical machine. 
2. The container abstraction
> Essentially this is just a box of "stuff" that has been provisioned to exist independently on the AWS infrastructure. All the components such as libraries, frameworks and other dependancies are all contained inside the box.
3. The function abstraction
> A function can be how things work or how things are related. If you have a windows server then you have the responsibility to make sure that it funcitons correctly. This includes any maintanace or upgrade needs. At the function abstraction, AWS provides an enviroment to run a single function. This single function will manage all the funtions that exist within a certain enviroment. A user will no longer need to track or any aspect of the physical enviroment as this is all handled by AWS.
4. The bare metal abstraction
> Having bare metal abstraction means having a virtual machine that controls the hardware but does not have any software (OS or application) defined. This will a user to execute instructions directly on the logic hardware without an intervening operation system or application.
5. The full container abstraction
> At this level of abstaction a user is solely focused on building applications and letting AWS handle everything else from how a resource is allocated to scaling of resources. 
##     What are the control plane and data plane responsible for in container abstraction?
> The control plane is exposing the API and interfaces to define, deploy and lifecycles. The control plane can be described as "the source of truth" as it holds the most up-to-date configurations regarding all the pieces of the container. This is also where data back and forth can be controlled. What data can transmit in and out, what security policies are needed, what information is contained in the data packets ets. 
> The data plan is responsible for providing capacity so that containers can run and connect to a network. This is where what an applicaiton does or how it behaves is implemented. 
##     Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
> AWS Lambda falls in the function abstraction. It is special because you can run any code without thinking about servers or clusters. It works by responding to events in the code. AWS Lamba takes these events and computes and manages the resources needed as each event is triggered. 

