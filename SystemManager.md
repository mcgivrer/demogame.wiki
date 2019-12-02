System manager is the manager of all game systems (sic).

A system is a Singleton service to be used by multiple tenants and will provide one spécifique domain. The StateManagerSystem is one those services, the SoundSystem or the ResourceManagerSystem are also other services.

The SystemManager itself is one of them, but having the specific role of being there parent.

From the Game class, SystemManager will be the first to be instatiated. And then, adding other system instance to the manager, there will be all available to any other system.

The ease of this approach is that at any time, you can add or.remove a service, and dispose there resources.

## The System

A system is an interface to provide minimalistic method to manage the system lifecycle.