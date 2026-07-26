>   ## C. Wyatt Polasek & Zach Breene
        A6 - UM Profiling
        finalthoughts.md

> 1. Acknowledgements
        - Help from TAs
        - profile.pdf Instructions Document
        - 411 Class Notes
        - Github Copilot
        - The Rust Programming Language Online Book: https://doc.rust-lang.org/stable/book/
        - Samply: https://share.firefox.dev/4ag6mUf
        - Hyperfine
        - TA Discord Server Questions
        - Stack Overflow Discussions

> 2. Most Time Consuming Routine and Improving Assembly Code
    
        The most time consuming routine would be the decode instructions function in instructions.rs.
                
                Address:        rum::instructions::decode_instruction

        After examining the assembly code for our RUM, we identified several specific ways the code could be improved in these ways.

        a. Reducing Unnecessary Memory Accesses
        The assembly code involves frequent data movements between registers and the stack. This can be optimized by keeping more data in registers, which could be accessed more quickly. By minimizing memory accesses we can reduce the time spent on data transfer, leading to faster overall execution times
                        
                Example Unnecessary Memory Access: (‘move qword ptr [rsp + 16], rax’)

        b. Optimizing Instruction Flow
        Our code uses conditional jumps and a jump table for decision making. Although we do have an efficient jump table, it may not be the most well optimized.
        Considering this, we could reduce the complexity of conditions leading to jumps and minimize the total number of jumps. By decreasing the
        instruction path length and optimizing flow predictability for the CPU’s branch predictor we can improve the performance speeds.


> 3. How many hours did we spend analyzing the assignment?

        Approximately 13-15 Hours.

> 4. How many hours did we spend solving the problems after our analysis?

        Approximately 4 Hours.