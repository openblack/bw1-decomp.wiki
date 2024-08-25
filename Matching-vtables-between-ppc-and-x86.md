Example of matching the virtual table and its functions for `CreatureRoom`.

Needed:
- a no-cd version of runblack.exe for x86
- the Mac ppc version of Black__White
- ghidra
- the json database loaded into ghidra using the scripts in this repo under `scripts/ghidra`

## Steps

Let's take `CreatureRoom` as an example. The address of the vtable (x86 `0099eb30`) was found using a strategy like the one described in [[Finding-Class-virtual-tables]]

1. As you can see, we haven't defined the members of `TempleRoomVftable`. We can go see `CreatureRoom::RTTI_Complete_Object_Locator` to find more info about the class inheritance

![image](https://github.com/user-attachments/assets/fcc0deb3-3572-4943-8758-c4d04fb2b4ef)

2. It only inherits from `TempleRoom` .

![image](https://github.com/user-attachments/assets/7197545b-9a6a-4f29-960d-eea3b416b124)

3. We can have a look at the vtable of `TempleRoom` at x86 `0099eec4` and we see that all the functions are declared but not named and the types aren't defined.
The `CreatureRoom` vftable has two more functions.

![image](https://github.com/user-attachments/assets/69531e58-a305-415f-9f5f-d9616ebdb700)

4. We can declare the `CreatureRoomVftable` type to encompass the missing two functions

![image](https://github.com/user-attachments/assets/6acb2e45-8188-4f3b-9f51-d7f4e102935c)

5. Now hopping into the ppc version let's try to find the vftable. It can be a little more tricky. 

a. 1st way: Look at the constructor. At some point it will assign the vftable, after calling parent class constructors and before calling any other function.
In the disassembler we see that there's a fetch at `-0x5890` away from `toc`, so we go to `toc -0x5890`.
There we see a pointer to a string that we can follow and will lead to the vftable

![image](https://github.com/user-attachments/assets/80d6d8cb-8be0-46ef-9712-ea19b8df1f73)
![image](https://github.com/user-attachments/assets/95188652-346e-44d9-80dd-c5840bd2c42a)
![image](https://github.com/user-attachments/assets/379540e0-01ee-4efd-98e5-7aa940f8b27b)
![image](https://github.com/user-attachments/assets/f3d995a2-92dd-456a-9a1a-e45de86d0ed4)

b. 2nd way: Try to find the vftable from the RTTI string. Follow the xref and you will find the vftable

![image](https://github.com/user-attachments/assets/6f72ddb0-cce9-4242-9eda-daa8bdf9c60e)

6. The string address is xrefed from the vftable.
You will see that in ppc the vftable is a little different. First, the RTTI info pointer is part of the vftable at offset 0, then there's an empty 32 bits.
Following all that though, there will be function pointers.

Each of these pointers is named thankfully and they will mostly match 1-to-1 with x86 in order. There is an exception if there are functions with the same name e.g `Foo:Bar(int); Foo::Bar(int, char)`

![image](https://github.com/user-attachments/assets/19550ff6-69f8-4966-9070-4a1a04dffb7a)

7. Once you explore each function, you get their names and their arguments. You can then use this to define function pointer definitions for the vftable in x86. You can also go to each pointer in x86 and name those functions accordingly. Note that there are two entries called `InitEngine` and they might not be in the same position in the vftable.

![image](https://github.com/user-attachments/assets/36b8c16a-763f-4fc2-8a0c-7c1fa0504b72)

It's very useful to do this will base classes. I've done with with `Base` and `GameThing` because it will name a lot of slots in the vftables of many of the child classes.