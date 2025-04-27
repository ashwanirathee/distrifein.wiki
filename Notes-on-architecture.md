The elements of a process are mentioned below where I assume we have crash stop processes:

<img src="https://i.imgur.com/EecfqwT.png" width="50%" />

We have these layers also in every process I run where the different layers communicate with 
each other via events which are managed by shared event bus. All components are designed to be 
modular and only communicating via events.

<img src="https://i.imgur.com/odZtexd.png" width="50%" />

One of the positive things about this project it emulates this below mentioned architecture
really well where each component is independent, modular and communicates via event based system.
We have implemented atleast three broadcast methods namely: Best Effort Broadcast, Reliable Broadcast,
Uniform Reliable Broadcast. We also have failure detection via heartbeat based method. Channels 
and links are implemented with TCP.

<img src="https://i.imgur.com/60NVnPs.png" width="50%" />
