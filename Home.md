# Questions
### Who is the target audience?
Some people want to tweak a working bot, and others want to build it from scratch. The tweakers have many existing open-source bots to work from already. Too often the sandboxers want to do it all themselves and burn out quickly. This framework should help those who want the experience of assembling a bot themselves by providing the toolbox to avoid tedious low-level coding, and an architecture that guides users away from design problems.

### Framework vs Library? How far should it be from a working bot?
Start with high-quality, modular components which have well-defined functions. Build towards a more complete AI skeleton.

### What are the levels of abstraction?
- Micro: small-scale unit behavior - scouting, kiting, squads, drops
- Tactical: coordinated group behavior - army movement, tank pushes, defense
- Strategic: long term decision making - build orders, unit composition, economy

# Resources
## Concurrent coding style

- https://sourceforge.net/p/sobjectizer/blog/2016/02/how-actor-model-can-be-used-inside-single-process-c-applications/
- Libraries
    1. **MiLi coroutines** https://github.com/MariadeAnton/MiLi/blob/master/mili/coroutines.h Tiny, switch+macro.
    2. **CO2** https://github.com/jamboree/co2 Promise+Lamba+Macro. Much faster then Boost.Coroutine
    3. **C++14 Coroutines** https://github.com/jbandela/stackless_coroutine Promise+Lambda. Needs testing and benchmarks
    4. **Boost.Fiber** https://github.com/boostorg/fiber
    
- Frameworks
    1. **CAF** https://actor-framework.org/ - C++ Actor Framework, message passing and promise-chain style async. Although it may have some network baggage.
    2. **QP Framework** http://www.state-machine.com/qpcpp/index.html- actors, generated from UML state machines. Targeted towards realtime systems.

## Event-Based programming
Reactive programming to events.
- Fast signals libraries
    1. https://github.com/NoAvailableAlias/nano-signal-slot
    2. https://github.com/miguelmartin75/Wink-Signals
    3. LibSig++ slower but safer http://libsigc.sourceforge.net/index.shtml
    4. C++11 Impossibly fast delegates, https://github.com/marcmo/delegates