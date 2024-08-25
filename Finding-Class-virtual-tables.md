Example finding the virtual table for `GData`.

Needed:
- a no-cd version of runblack.exe for x86
- the Mac ppc version of Black__White
- ghidra

## Steps

1. Search GData in strings. If I get something that looks like `.?AV----@@` then I know that's part of the RTTI information

![image](https://github.com/user-attachments/assets/43e79fbf-ae6f-4761-a4f0-ac996acc64da)

2. From the base of the `GData::RTTI_Type_Descriptor` I want to fix xrefs to it.
A lot of times the xrefs are already there.
In this case, there are none found, so I do a memory search for `00be8988`

![image](https://github.com/user-attachments/assets/9db68c3f-aabf-4e25-bed7-5924ee23e7d8)

3. I go to both addresses and convert them to pointers
What I'm looking for is data that looks like  `RTTICompleteObjectLocator`. This pointer will be at the `+0xc` offset of it and will be followed by another pointer.

![image](https://github.com/user-attachments/assets/142199be-7f80-481e-ba02-b984b2b62467)

4. So this data looks like a match.

![image](https://github.com/user-attachments/assets/35dd3a8a-5757-42eb-9d66-bd0d7eaa4b50)

5. If I go to an offset of `-0xc` I can set the type to `RTTICompleteObjectLocator` and it indeed looks correct.

![image](https://github.com/user-attachments/assets/2c483ad8-beea-4022-87fb-7c7cf0b48bca)

6. With this, you can follow the pointer `pClassDescriptor` and set that address as type `RTTIClassHierarchyDescriptor`

![image](https://github.com/user-attachments/assets/45b9c78e-9ff4-4e90-9192-b76bfedeaa5b)

7. Now, back at the `RTTICompleteObjectLocator` for `GData`, you want to follow the xref to it. If there are none, do a memory search for the address.

![image](https://github.com/user-attachments/assets/430de340-95e4-438a-b2c4-28e6fb95cac5)

8. There will be a pointer to the `RTTICompleteObjectLocator` which is followed by a list of function addresses at `+0x4`. The list of  is the virtual table for GData (`__vt__5GData` as it's called on mac)

![image](https://github.com/user-attachments/assets/8997158e-8c2d-49fd-a025-9135a3b26629)

9. Since we know that `GData` subclasses `Base`, we can set the vtable as type `BaseVftable`. Any unnamed function is a new function that's unique to GData, in this case it's only the destructor.

![image](https://github.com/user-attachments/assets/fbacace7-a593-4dff-95a0-28a19a8cacbb)

10. Now in the mac ppc version, I usually look in strings first because sometimes it doesn't find the function by name

![image](https://github.com/user-attachments/assets/7a57624d-9cbf-4b64-8b9f-2ecc14615797)

11. As you can see in this case, the debug info wasn't fully parsed and the function isn't defined but if you scroll up you can find it

![image](https://github.com/user-attachments/assets/a63e9374-8240-4ea9-9c8a-94bc390cde98)

12. Once defined you can see it gets the right name. And you can compare with win x86 version. If you're satisfied that it's the same function, you can go and name the x86 version accordingly

![image](https://github.com/user-attachments/assets/44f51456-f2d6-4ff6-b256-10a8fef28ebb)

13. Another really important thing here is that the struct size is sometimes in the destructor.

```c
.__dl__4BaseFPvUl(param_1,0x28);
```

There the size is `0x28`. This is the size of `GData`. Note that sometimes it's different between x86 and ppc