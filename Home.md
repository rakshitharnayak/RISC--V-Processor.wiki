
Block Diagram:

![Copy of riscv_architecture](https://github.com/rakshitharnayak/RISC--V-Processor/assets/73732585/79158b43-60e5-4bd9-8ff2-aaab905b8004)

//explain

Data Path for R type Instruction:

<img src="https://github.com/Shreyast27/Computer-architecture/assets/102989131/7e28b074-0bc7-49c3-a65c-f6a05523d1e9" width=700>

 R-type instructions use three registers as operands: two as sources, and one as a destination

 The 32-bit instruction has six fields: op, rs1, rs2, rd, funct3, and funct7. Each field is five or seven bits, as indicated. All R-type instructions have an opcode of 33. R-type instructions can handle **_add, sub, and, or and slt_**. All of these instructions read two registers from the register file, perform some ALU operation on them, and write the result back to a third register in the register file.


 Instruction Format for some of the R-type instructions is shown below:


![RTyPE_inst drawio](https://github.com/rakshitharnayak/RISC--V-Processor/assets/73732585/4126e7fe-d42a-4708-9231-0710bdd54630)

Ex: ADD X8,X12,X11

![addinst drawio](https://github.com/rakshitharnayak/RISC--V-Processor/assets/73732585/ecfcb2c5-26a7-4654-98b9-c26de5aa4fa5)
