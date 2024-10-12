# System Management Outline
- Module 1: Linux Boot Process
- Module 2: Kernel Modules
- Module 3: Network Configuration
- Module 4: Storage Management
- Module 5: Localization options
- Module 6: Software Management
- Module 7: Files & Directory Management, Processing & Redirection
- Module 8: Service Management with `Systemd` & `SysVinit`
- Module 9: Server Roles
- Module 10: Linux Backup, Restore & Compression
- Module 11: Process Management
- Module 12: Linux System Management Updates     

# 1. Linux Boot Process
+ 4 Phases of boot process
1. Bootstrap 
2. Bootloader
3. Kernel 
4. Initialization

![image](https://github.com/user-attachments/assets/b17e3071-6fe5-47f4-8b90-7221b6265e7d)

## 1.1 Bootstrap phase
- responsible for **testing & bringing hardware up**
- find the _location of the bootloader_.
- Options:
i) BIOS
ii) UEFI/EFI
iii) PXE

