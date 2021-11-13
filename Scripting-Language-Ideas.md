# Prior Art
https://github.com/Ouroboros/EDDecompiler

Here's an example of a python script as decompiled by EDDecompiler for Sky/Crossbell games:
![EDDecompiler](https://user-images.githubusercontent.com/69110695/141374687-4e6c86ef-6bb1-4bfe-8930-ea36aed32498.png)

The goal is to have something similar while improving it as much as possible.

Some improvements we could make:

- EDDecompiler requires Python to be installed and some libraries as well, which can be troublesome. We can fix that by not using Python but a custom language that we would define ourselves.
- Some instructions are a bit difficult to read. On the above screenshot, the "Jc" corresponds to OP Code 5 in Cold Steel where a jump is performed depending on some conditions (mainly scenario flags to control the story flow). I think it can be translated into another syntax where conditions are more apparent.
- Modders have found a lot of OP codes uses, so readability overall can be improved. We can also include TBL content (in the form of constants such as ID_REAN, ID_ALISA, ... instead of 0x00, 0x01), which would also help readability and help the users.

# Instruction Set Documentation

We need to decompile the binary inside the dat files into some sort of ASM format that is readable by humans. The current tool can give each instruction a name and list their operands and types, which represents most of the decompilation process (it's the disassembling part).

However, the recompilation process is left entirely to the xlsx file which contains the type of each operand, and indicates to the tool how to translate each operand into binary.

If we are to use a scripting language, we also need a way to know the types of the operands, which are not apparent without a function prototype.
Thus, we need to document the type, size (in bytes), names and description of each instruction. It also adds to safety and prevents the user to mess up their file with incorrect instructions (but also prevents them to be creative, which is why we need to keep the XLSX format which gives more freedom).

An instruction is not defined only by its op code, but also by its control bytes.

Once this documentation is completed, the tool can read it and know exactly how to parse the scripting language and recompile it into binary.

# Language choice

We need this language to:

- Be simple (no type apparent in the script part, but could have some in the instructions set definition)
no need for return values, no need for arithmetic
- Be safe (should not let compile into dat if something is wrong, like an unrecognized function, too many parameters, unparsable parameters, etc)
- Have a binding to C++ in order to let the "already existing logic for header creation and pointers update" do the work. Also this would facilitate the conversion between XLSX, DAT, and this new code format.

**The Fifth Instruction:**\
\
This one is a challenge that needs to be adressed when chosing the language, because it can take any number of operands, since it finishes only when it reaches a 0x01 byte. This can lead to a very long instruction. It is also manipulating conditions which are better translated
into a if / else statement rather than a simple function call. Thus we are looking for the most readable syntax there is for this type of instruction. Here's one of its use case in CS4:
![image](https://user-images.githubusercontent.com/69110695/141621361-b2f5e35a-09d9-4934-b45f-62f5a66e8bf3.png)
My understanding is that the byte "28" is one of the multiple operators accepted by this instruction, this particular one allowing to call an instruction passed as operand.

Once the 0x01 byte is reached, there is always a pointer at the end of the instruction.\
Here's the code decompiled with Ghidra:\
![image](https://user-images.githubusercontent.com/69110695/141640394-07c14a3a-04ea-4e77-8f42-541bc784d42a.png)\
We can see that the sequence of operators/conditions/instructions is meant to return a value, and if it equals to 0, we use the pointer at the end of the instruction, otherwise we ignore it and proceed with the flow of the file.

The sequence of actions can contain 37 different operators, which I will try to list below. 
They also might operate on an array of operands (uint) of size 99 (size is hardcoded) noted operands here.
For simplicity we call the last operands added "a" and "b" with a the most recent one.
We also introduce the variable i which denotes the number of an operand in the sequence.

| BYTE VALUE    | Meaning       |
| ------------- | ------------- |
| 0             | Adds the integer following this operator to the list of operand (a = x) |
| 1             | Stops the sequence |
| 2             | EQUAL (a == b) |
| 3             | NOT EQUAL (a != b)|
| 4             | LESS THAN (b < a)|
| 5             | GREATER THAN (b > a)|
| 6             |   |
| 7             | Stop the sequence  |
| 8             | Stop the sequence  |
| 9             | Stop the sequence  |
| 10             | Stop the sequence  |
| 11             | Stop the sequence  |
| 12             | Stop the sequence  |
| 13             | Stop the sequence  |
| 14            | Stop the sequence  |
| 15             | Stop the sequence  |
| 16             | Stop the sequence  |
| 17             | Stop the sequence  |
| 18             | Stop the sequence  |
| 19             | Stop the sequence  |
| 20             | Stop the sequence  |
| 21             | Stop the sequence  |
| 22             | Stop the sequence  |
| 23             | Stop the sequence  |
| 24             | Stop the sequence  |
| 25             | Stop the sequence  |
| 26            | Stop the sequence  |
| 27             | Stop the sequence  |
| 28             | Stop the sequence  |
| 29             | Stop the sequence  |
| 30             | Stop the sequence  |
| 31             | Stop the sequence  |
| 32             | Stop the sequence  |
| 33             | Stop the sequence  |
| 34             | Stop the sequence  |
| 35             | Stop the sequence  |
| 36             | Stop the sequence  |
| 37             | Stop the sequence  |