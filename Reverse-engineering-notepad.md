This page details reverse engineering efforts on closed-source censorship circumvention systems for research purposes.

# Freegate

## IP address dumping

We can easily dump IP addresses by turning off the Internet connection, running Freegate, and then doing a memory dump using `gdb`. Of course Freegate would be running Wine.

[ZIP archive containing dumped memory core and output of an IP address grep on strings.](https://mega.co.nz/#!CEZSBS4S!rC7ae8RlKoAFDEPoNw-BOKSWSKm0MrSgOuJRdYYhxM4) This dump was done on `fg742p.exe`, the latest as of writing.

# Ultrasurf