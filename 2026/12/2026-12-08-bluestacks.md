Before disabling any content in relation to this takedown notice, GitHub  
- contacted the owners of some or all of the affected repositories to give them an opportunity to [make changes](https://docs.github.com/en/github/site-policy/dmca-takedown-policy#a-how-does-this-actually-work).  
- provided information on how to [submit a DMCA Counter Notice](https://docs.github.com/en/articles/guide-to-submitting-a-dmca-counter-notice).  
  
To learn about when and why GitHub may process some notices this way, please visit our [README](https://github.com/github/dmca/blob/master/README.md#anatomy-of-a-takedown-notice).  
  
---  
  
**1. Are you the copyright holder or authorized to act on the copyright owner's behalf?**  
  
Yes, I am authorized to act on the copyright owner's behalf.  
  
**2. Are you submitting a revised DMCA notice after GitHub Trust & Safety requested you make changes to your original notice?**  
  
No.  
  
**3. Does your claim involve content on GitHub or npm.js?**  
  
GitHub  
  
**4. Please describe the nature of your copyright ownership or authorization to act on the owner's behalf.**  
  
I am [private] at Bluestacks. The copyrighted work claimed in this  
notice consists of modifications to the Android kernel that were written by the  
Company's employees in the course of their employment. I am submitting this notice  
on the Company's behalf with its authorization.  
  
**5. Please provide a detailed description of the original copyrighted work that has allegedly been infringed.**  
  
The original work is the Company's own, unpublished modifications to the Android  
Common Kernel, as maintained in the Company's private repository  
"[private]" ([private], private).  
  
We want to be precise about what is and is not being claimed:  
  
- This repository is built on the Android Common Kernel and the Linux kernel.  
  Those upstream components are copyrighted by their respective owners and are  
  licensed under GPLv2. We do not claim them, and nothing in this notice asks  
  GitHub to remove them.  
- What we claim is the Company's own work: 64 commits, authored between  
  14 July 2023 and 12 October 2026 by the Company's engineers, that implement  
  the Company's product-specific kernel changes. These include its page-cache  
  reclaim mechanism, its kernel hooks, its ashmem support, its virtual-device  
  and storage adjustments, and its kernel build configurations. These  
  modifications are unpublished work of the Company. The Company has never  
  published them or licensed them under any open-source license.  
  [private]
  
Each of the 64 commits is listed in Appendix A.  
  
**6. If the original work referenced above is available online, please provide a URL.**  
  
It is not publicly available. Its only online location is the private  
repository in section 5.  
  
**7. Please clearly state that the entire repository is infringing, OR provide the specific files within the repository you would like removed.**  
  
We are claiming specific files, not the entire repository.  
  
The Company's modifications appear in 7 of the repository's 8 branches. The  
last column gives the number of files claimed in that branch; the files  
themselves are listed in Appendix B.  
  
[private]  
  
The remaining branch, `aosp16-sync`, contains no Company commits and is not  
part of this claim.  
  
How this scope was determined. We compared every commit in the repository  
against the public upstream sources: the Android Common Kernel  
(android.googlesource.com/kernel/common and its GitHub mirror) and the Linux  
kernel (torvalds/linux and gregkh/linux). Every commit in the repository is  
either an upstream commit or one of the 64 Company commits in Appendix A. For  
each branch, the files listed in Appendix B are exactly the files that differ  
between the branch's tip and the upstream base commit in the table above, and  
every one of them is a file that a Company commit changed.  
  
**8. Please provide URLs for each infringing file.**  
  
The full list, branch by branch, is in Appendix B (275 URLs in total).  
  
**9. Do you claim to have any technological measures in place to control access to your copyrighted content?**  
  
No  
  
**10. Forks - each fork is a distinct repository and must be identified separately.**  
  
This repository currently has no forks. It was created on 23 October 2026  
under the name `[private]` and was later renamed `kernel-common-bst`;  
it is now a standalone repository. Its 39 tags all point to commits  
contained in the branches listed in section 7. It is the only public copy of  
this work of which we are aware.  
  
**11. Is the work licensed under an open source license?**  
  
In part, and we are not claiming the licensed part. The upstream Android  
Common Kernel and Linux kernel source in this repository is licensed under  
GPLv2 by its copyright owners. The work claimed in this notice - the Company's  
own modifications - is not licensed under any open-source license and has  
never been published by the Company.  
[CONFIRM BEFORE SENDING: keep the preceding sentence only if it is true.]  
  
**12. What would be the best solution for the alleged infringement?**  
  
Reported content must be removed. The Company's modifications should be  
removed from every branch listed in section 7. Because they are committed to  
each branch's history, this requires removing the Company's commits from  
those branches or deleting those branches.  
  
**13. Do you have the alleged infringer's contact information? If so, please provide it.**  
  
The only contact information we have is the GitHub username "vrilly".  
  
**14. Good faith belief**  
  
I have a good faith belief that use of the copyrighted materials described  
above on the infringing web pages is not authorized by the copyright owner, or  
its agent, or the law.  
  
**15. Fair use**  
  
I have taken fair use into consideration. The files listed in Appendix B  
contain the Company's unpublished modifications and are hosted without  
authorization; hosting them serves no transformative purpose.  
  
**16. Sworn statement**  
  
I swear, under penalty of perjury, that the information in this notification  
is accurate and that I am the copyright owner, or am authorized to act on  
behalf of the owner, of an exclusive right that is allegedly infringed.  
  
**17. Guide**  
  
I have read and understand GitHub's Guide to Submitting a DMCA Takedown  
Notice.  
  
**18. Telephone number or physical address**  
  
[private]  
  
**19. Signature**  
  
[private]  
[private]  
[private]  
[private]  
  
---  
  
**Appendix A - the Company's 64 commits**  
  
[private]  
  
---  
  
**Appendix B - infringing files, by branch**  
  
In each branch, every file below contains modifications made by the Company's commits  
(Appendix A) and differs from the upstream Android Common Kernel at that point.  
  
**Branch `aosp16-bst` - 47 files**  
  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/arch/x86/boot/header.S  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/arch/x86/configs/bst-x86_64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/arch/x86/kernel/setup.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/acpi/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/android/binder.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/ata/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/ata/ahci.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/ata/ahci.h  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/ata/libahci.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/ata/libata-sata.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/char/misc.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/cpuidle/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/input/evdev.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/input/input.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/media/v4l2-core/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/drivers/tty/vt/vt_ioctl.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/bst_hooks.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/bst_hooks.h  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/drop_caches.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/exec.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/notify/inotify/inotify_user.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/open.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/proc/array.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/proc/generic.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/proc/task_mmu.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/proc_namespace.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/readdir.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/stat.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/fs/statfs.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/include/linux/mm.h  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/include/linux/pagemap.h  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/init/Kconfig.gki  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/init/main.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/kernel/cgroup/cgroup.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/kernel/kallsyms.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/kernel/ptrace.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/kernel/resource.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/kernel/sysctl.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/mm/mmap.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/mm/mprotect.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/mm/page_alloc.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/mm/vmpressure.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/mm/vmscan.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/security/lsm_audit.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/security/selinux/avc.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst/sound/pci/intel8x0.c  
  
**Branch `aosp16-bst-6.12` - 6 files**  
  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst-6.12/arch/x86/boot/header.S  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst-6.12/arch/x86/configs/bst-x86_64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst-6.12/arch/x86/kernel/setup.c  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst-6.12/drivers/acpi/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst-6.12/drivers/cpuidle/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/aosp16-bst-6.12/init/main.c  
  
**Branch `bst-v16.0.0` - 44 files**  
  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/arch/x86/boot/header.S  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/arch/x86/configs/bst-x86_64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/arch/x86/include/asm/apic.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/arch/x86/kernel/apic/apic_flat_64.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/arch/x86/kernel/setup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/acpi/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/android/binder.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/ata/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/ata/ahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/ata/ahci.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/ata/libahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/ata/libata-sata.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/char/misc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/cpuidle/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/input/evdev.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/input/input.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/media/common/videobuf2/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/drivers/tty/vt/vt_ioctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/bst_hooks.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/bst_hooks.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/drop_caches.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/exec.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/namei.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/open.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/proc_namespace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/readdir.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/fs/stat.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/include/linux/mm.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/include/linux/pagemap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/include/linux/swap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/init/main.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/kernel/cgroup/cgroup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/kernel/kallsyms.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/kernel/ptrace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/kernel/resource.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/kernel/sysctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/mm/filemap.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/mm/page_alloc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/mm/vmpressure.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/mm/vmscan.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/security/lsm_audit.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/security/selinux/avc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.0/sound/pci/intel8x0.c  
  
**Branch `bst-v16.0.2` - 44 files**  
  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/arch/x86/boot/header.S  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/arch/x86/configs/bst-x86_64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/arch/x86/include/asm/apic.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/arch/x86/kernel/apic/apic_flat_64.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/arch/x86/kernel/setup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/acpi/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/android/binder.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/ata/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/ata/ahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/ata/ahci.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/ata/libahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/ata/libata-sata.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/char/misc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/cpuidle/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/input/evdev.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/input/input.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/media/common/videobuf2/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/drivers/tty/vt/vt_ioctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/bst_hooks.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/bst_hooks.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/drop_caches.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/exec.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/namei.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/open.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/proc_namespace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/readdir.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/fs/stat.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/include/linux/mm.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/include/linux/pagemap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/include/linux/swap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/init/main.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/kernel/cgroup/cgroup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/kernel/kallsyms.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/kernel/ptrace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/kernel/resource.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/kernel/sysctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/mm/filemap.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/mm/page_alloc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/mm/vmpressure.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/mm/vmscan.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/security/lsm_audit.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/security/selinux/avc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.2/sound/pci/intel8x0.c  
  
**Branch `bst-v5.22.210-A16` - 44 files**  
  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/arch/x86/boot/header.S  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/arch/x86/configs/bst-x86_64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/arch/x86/include/asm/apic.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/arch/x86/kernel/apic/apic_flat_64.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/arch/x86/kernel/setup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/acpi/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/android/binder.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/ata/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/ata/ahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/ata/ahci.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/ata/libahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/ata/libata-sata.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/char/misc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/cpuidle/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/input/evdev.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/input/input.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/media/common/videobuf2/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/drivers/tty/vt/vt_ioctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/bst_hooks.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/bst_hooks.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/drop_caches.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/exec.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/namei.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/open.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/proc_namespace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/readdir.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/fs/stat.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/include/linux/mm.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/include/linux/pagemap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/include/linux/swap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/init/main.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/kernel/cgroup/cgroup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/kernel/kallsyms.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/kernel/ptrace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/kernel/resource.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/kernel/sysctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/mm/filemap.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/mm/page_alloc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/mm/vmpressure.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/mm/vmscan.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/security/lsm_audit.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/security/selinux/avc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v5.22.210-A16/sound/pci/intel8x0.c  
  
**Branch `bst-v16.0.1-polar_mac` - 45 files**  
  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/arch/arm64/configs/bst-arm64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/arch/x86/boot/header.S  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/arch/x86/configs/bst-x86_64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/arch/x86/include/asm/apic.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/arch/x86/kernel/apic/apic_flat_64.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/arch/x86/kernel/setup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/acpi/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/android/binder.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/ata/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/ata/ahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/ata/ahci.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/ata/libahci.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/ata/libata-sata.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/char/misc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/cpuidle/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/input/evdev.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/input/input.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/media/common/videobuf2/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/drivers/tty/vt/vt_ioctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/bst_hooks.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/bst_hooks.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/drop_caches.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/exec.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/namei.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/open.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/proc_namespace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/readdir.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/fs/stat.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/include/linux/mm.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/include/linux/pagemap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/include/linux/swap.h  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/init/main.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/kernel/cgroup/cgroup.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/kernel/kallsyms.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/kernel/ptrace.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/kernel/resource.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/kernel/sysctl.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/mm/filemap.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/mm/page_alloc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/mm/vmpressure.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/mm/vmscan.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/security/lsm_audit.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/security/selinux/avc.c  
https://github.com/vrilly/kernel-common-bst/blob/bst-v16.0.1-polar_mac/sound/pci/intel8x0.c  
  
**Branch `a16-mac-kernel-ashmem` - 45 files**  
  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/arch/arm64/configs/bst-arm64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/arch/x86/boot/header.S  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/arch/x86/configs/bst-x86_64_defconfig  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/arch/x86/include/asm/apic.h  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/arch/x86/kernel/apic/apic_flat_64.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/arch/x86/kernel/setup.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/acpi/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/android/binder.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/ata/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/ata/ahci.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/ata/ahci.h  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/ata/libahci.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/ata/libata-sata.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/char/misc.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/cpuidle/Kconfig  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/input/evdev.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/input/input.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/media/common/videobuf2/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/drivers/tty/vt/vt_ioctl.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/Makefile  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/bst_hooks.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/bst_hooks.h  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/drop_caches.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/exec.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/namei.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/open.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/proc_namespace.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/readdir.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/fs/stat.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/include/linux/mm.h  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/include/linux/pagemap.h  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/include/linux/swap.h  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/init/main.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/kernel/cgroup/cgroup.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/kernel/kallsyms.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/kernel/ptrace.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/kernel/resource.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/kernel/sysctl.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/mm/filemap.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/mm/page_alloc.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/mm/vmpressure.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/mm/vmscan.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/security/lsm_audit.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/security/selinux/avc.c  
https://github.com/vrilly/kernel-common-bst/blob/a16-mac-kernel-ashmem/sound/pci/intel8x0.c  
