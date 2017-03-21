Welcome to the bwai-common-fwd wiki!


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