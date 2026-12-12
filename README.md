ZFSM is a C++ library for hierarchical finite state machines.
(The 'Z' in 'ZFSM' stands for 'ultimate' since 'Z' is the last letter in the English alphabet.) Its main features are as follows:

- Header-only.
- Small footprint, currently just over 1700 lines of code.
- Adhering to C++17 as implemented in GCC and Clang.
- Six types of states are supported:
  1. Top states.
  2. Superstates. 
  3. Composite states which consist of concurrent regions.
  4. Basic states.
  5. Initial and final states.
- Six types of arrows (transitions) are supported:
  1. React.
  2. Continue.
  3. Abort and ImmediateAbort.
  4. Suspend and ImmediateSuspend.
- Besides user-specified payloads associated with any type of arrow, payloads can also be associated 
with hierarchical states and concurrent regions. Specifically, ZFSM provides four types of payload-carrying <i>context actions</i>:
  1. OnEntry and OnExit, that is to say, on entering or exiting a state or region.
  2. DoFront and DoBack, that is to say, directly prior to or after any recursive execution sequence within a state or region.
- Strong emphasis on state modularity and reuse:
  - Superstate, composite states, and regions are formed by inheriting from inbuilt base class templates.
  - This approach supports expressing state hierarchies naturally in terms of object composition while, at the same time 
    and in combination with forbidding arrows that cross state boundaries,
    enabling object-oriented reuse patterns.
  - An easy-to-use signaling mechanism helps supplanting boundary-crossing arrows in an abstraction-oriented and encapsulation-preserving way.
- Using callables, normally lambdas, as guards and payloads on arrows and context actions.
- By default, ZFSM may be incur heap usage when constructing a state machine, but not at any point thereafter. Storing
aforementioned callables is the reason for that, as ZFSM moves them into instances of <tt>std::function</tt>.
- Optionally, <tt>std::function</tt> may be overridden by user-supplied callable types, in which case 
ZFSM in and of itself does not induce any heap usage at all.
- Mix-in architecture via which states and regions only ever instantiate the resources they need for carrying specific signals, arrows, and context actions.
- Deterministic, i.e. scheduling-free execution of concurrent regions. 
- Neither virtual inheritance nor RTTI used in implementing all this functionality.
- Configurable error handling.
- Free and open source, generous Apache 2.0 license.
- Inspired by the SyncChart approach to hierarchical finite state machines.

The ZFSM homepage with complete documentation is located at mbaldamus.com/zfsm . 
