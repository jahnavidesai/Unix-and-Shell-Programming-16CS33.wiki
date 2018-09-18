Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
command- efibootmgr

Option Description
1. -n
   -n|-- bootnext XXXX
    set BootNext to XXXX(hex)

2. -N
   -N|-- delete bootnext
         Delete BootNext

3. -o
   -o|--bootorder XXXX,YYYY,ZZZZ
    Explicitly set BootOrder(hex)

4. -O
   -O|-- delete-bootorder
         Delete BootOrder

5. -p
   -p|-- part PART
   Partition number containing the boot loader (defaults to 1)