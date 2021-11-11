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

We need to decompile the binary inside the dat files into some sort of ASM format that is readable by humans. The current tool can give each instruction a name and list their operands and types, which represents most of the decompilation process. 

However, the recompilation process is left entirely to the xlsx file which contains the type of each operand, and indicates to the tool how to translate each operand into binary.

If we are to write a custom language, we also need a way to know the types of the operands, which is not apparent without a function prototype.
Thus, we need to document the type, size (in bytes), names and description of each instruction. 

An instruction is not defined only by its op code, but also by its control bytes.

Once this documentation is completed, the tool can read it and know exactly how to parse the scripting language and recompile it into binary.

# Language requirements

We need this language to be:
- Simple
- Safe (should not let compile into dat if something is wrong, like an unrecognized function, too many parameters, etc)
