# Events
__`Defined in <Events.hpp>`__  
__template \<  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; typename FunctionSignature,   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; bool KeepOrder = true,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; typename Allocator = std::allocator\<Call\<FunctionSignature\>\>  
 \> class Event;__

A quick and easy way to modulate reactions to events within a program.

#### Template parameters
__`FunctionSignature`__ - Function signature to invoke. Must be of the form void(types0, type1, ..., typeN) with zero or more arguments.

__`KeepOrder`__ - Determines if the functions are invoked in the order they are hooked. Boost in performance if false. Defaulted as true.

__`Allocator`__ - Allocator for the call list, used in hooking and unhooking functions. Must take type 'Call\<FunctionSignature\>'. Internal mutex map not effected.

#### Member types
|Member type|Definition|
|-----------|------------|
|_Signature|FunctionSignature|
|_Allocator|Allocator|
|_CallType|Call\<FunctionSignature\>|
|Ordered|KeepOrder|

#### Member functions

##### Interface
|||
|---------|---|
|[Invoke](https://github.com/itstristanb/Events/wiki/Invoke)| Goes through the call list, invoking each function <br>___(public member function)___|

##### Capacity
|||
|-------|---|
|[CallListSize](https://github.com/itstristanb/Events/wiki/CallListSize)|Gets the size of the call list <br>___(public member function)___|

##### Modifiers
|||
|---------|---|
|[(Destructor)](https://github.com/itstristanb/Events/wiki/Destructor)|Clears the call list and removed itself from the mutex map <br>___(public member function)___|
|[Hook](https://github.com/itstristanb/Events/wiki/Hook)|Hooks a method or function to the call list <br>___(public member function)___|
|[HookFunctionCluster](https://github.com/itstristanb/Events/wiki/HookFunctionCluster)|Hooks multiple functions to the call list <br>___(public member function)___|
|[HookMethodCluster](https://github.com/itstristanb/Events/wiki/HookMethodCluster)|Hooks multiple methods to the call list <br>___(public member function)___|
|[Unhook](https://github.com/itstristanb/Events/wiki/Unhook)|Unhooks a function from the call list <br>___(public member function)___|
|[UnhookCluster](https://github.com/itstristanb/Events/wiki/UnhookCluster)|Unhooks a cluster functions from the call list hooked by one of the 'Cluster' member functions <br>___(public member function)___|
|[UnhookClass](https://github.com/itstristanb/Events/wiki/UnhookClass)|Unhooks all methods from the call list of the class hooked <br>___(public member function)___|
|[UnhookFunctions](https://github.com/itstristanb/Events/wiki/UnhookFunctions)|Unhooks multiple functions from the call list <br>___(public member function)___|
|[UnhookMethods](https://github.com/itstristanb/Events/wiki/UnhookMethods)|Unhooks multiple methods from the call list <br>___(public member function)___|
|[Clear](https://github.com/itstristanb/Events/wiki/Clear)|Clears all methods and functions from the call list <br>___(public member function)___|