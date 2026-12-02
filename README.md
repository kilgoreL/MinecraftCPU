# MinecraftCPU
This Minecraft CPU was construct using redstone circuits and boolean logic. It has 6 instructions,32 registers, and serveral components built for basic arithmetic. I completed this project in tandem with my Machine Organization and Assembly Language course in hopes to deepen my understanding of the topic. Although it has low practical use due to its extrmely high clock speed, it served its purpose well and made it much easier to understand how a computer works.

# Instruction Set
| Instruction | ADD | NAND | LDA | STA | LSR | BZR |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Argument | Register | Register | Immediate value -16<=x<=15 | Register | None | Immediate Value |
| Description | Adds a Register to the Accumulator and stores it in the Accumulator | NANDS a Register with the Accumulator and stores it in the Accumulator | Loads Accumulator with a sign extended version of the immediate value | Stores the Accumulator in a Register | Shifts the value in the Accumulator right one bit | Branches if the Accumulator is zero |

# Encoding
This CPU uses 8 bits for its instructions. The first 3 bits are the op code and the final 5 are the argument.

| Instruction | NAND | LDA | STA | LSR | BZR | ADD |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Op Code | 001 | 010 | 011| 100 | 101 | 111 |

# Components
<img width="2560" height="1440" alt="Labeled MinecraftCPU" src="https://github.com/user-attachments/assets/416b93b5-5b1a-464d-9850-eed85eb70f7a" />

| Color | 🔴 Red | 🟠 Orange | 🌕 Yellow | 🟢 Green | 🔵 Dark Blue | 🩵 Light Blue | 🟣 Purple | 🩷 Pink |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ID | Registers | Program Counter | Adder | Accumulator | Instruction Memory | LSR | NANDer | Control Unit |
| Description | 8-bit Registers used as memory for the program | This holds and increments the program counter by the desired amount | this takes an input from a register and the accumulator and stores it back in the accumulator | This is a special register used to help do arithmetic | Stores the 8-bit instructions that the machine runs | Preforms a logical shift right on the accumulator and stores it back in the accumulator | Takes an input from a register and the Accumulator and returns the NAND result back in the Accumulator | Takes the first 3 bits of the instruction and flips multiplexers to send the signal to other components |


# Credits
This Project was heavily inspired by Professor Greg Silber's Tiny CPU https://www.eecis.udel.edu/~silber/tinycpu/#/home. 

# Components/Example Gates

<img width="1470" height="956" alt="Image" src="https://github.com/user-attachments/assets/d2fa6df3-997f-4e0c-8b2e-fd6f05398a7c" />
