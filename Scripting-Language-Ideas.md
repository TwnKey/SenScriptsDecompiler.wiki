# Prior Art
https://github.com/Ouroboros/EDDecompiler

Here's an example of a python script as decompiled by EDDecompiler for Sky/Crossbell games:
![EDDecompiler](https://user-images.githubusercontent.com/69110695/141374687-4e6c86ef-6bb1-4bfe-8930-ea36aed32498.png)

The goal is to have something similar while improving it as much as possible.

Some improvements we could make:

- EDDecompiler requires Python to be installed and some libraries as well, which can be troublesome. We can fix that by not using Python but a custom language that we would define ourselves
- Some instructions are a bit difficult to read. On the above screenshot, the "Jc" corresponds to OP Code 5 in Cold Steel where a jump is performed depending on some conditions (mainly scenario flags to control the story flow). I think it can be translated into another syntax where conditions are more apparent
- Modders have found a lot of OP codes uses, so readability overall can be improved

# Pseudocode



