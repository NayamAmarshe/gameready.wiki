Ok, so I decided to write this because a lot of newbies struggle with Linux Gaming (I did too) so here's a post explaining everything in brief.

# Linux
It's a kernel (the core of an OS), not an OS but these days people like to call Linux based operating-systems as Linux too.

# WINE
WINE stands for __Wine Is Not an Emulator__. WINE converts the system calls made by Windows apps into Linux system calls. This enables us to run windows programs on Linux based Operating Systems.

# WINE Prefix
It's just a folder that contains WINE data and your installed Windows programs. It's usually found in your home directory and is hidden with the name `.wine`. That folder will contain a folder named `drive_c` that acts like a `C:\` drive. WINE lets you create as many prefixes as possible. Each prefix can have its own set of installed programs, dependencies and configuration. I personally just stick to the default prefix, it doesn't require any configuration and makes everything run smoothly.

# WINE Mono
WINE can convert Windows functions to Linux functions but sometimes, it's not possible. Windows uses something called a .NET Framework for applications, so WINE has created something like a .NET Framework of their own called WINE Mono. It's used to run Windows apps made with .NET Framework.

# WINE Gecko
It's WINE's version of internet explorer. It is used for programs that display an HTML page.

# Winetricks
It's like a manager for WINE Prefixes (WINE folders). It lets you install things like DirectX, Visual C++ and more. It also lets you launch WINE settings and uninstall apps installed through WINE. Very handy utility.

# Lutris
It's a game manager that uses several technologies to run games. Lutris is not just made for Windows games but also emulation.
Lutris can help you run Windows games with different versions of WINE and you can easily switch between WINE versions for each game.

# Proton
Proton is a version of WINE made by Valve (the creators of Steam). Proton comes with several gaming related patches.

# Proton-GE
GloriousEggroll is an engineer at RedHat organization. He has created a custom version of Proton with even more gaming related patches. So if Proton is WINE v2, Proton-GE is Proton v2. It's meant to be used with Steam. You can use an app called `ProtonUp-Qt` to install it.

# WINE-GE
It's also made by Glorious Eggroll. It's like Proton but for non-Steam games. You can use the app `ProtonUp-Qt` to install it in Lutris.

# FSYNC
It's a feature in newer kernels (enabled by default after v5.16) that lets you run games smoothly. Fsync is not available on many distros, that's why we install Xanmod Kernel.

# Xanmod Kernel
It's a kernel (the core of the operating system) that contains drivers and hardware related configuration. Xanmod contains extra performance patches so that your computer can run faster (not guaranteed but still). Xanmod kernels also come with FSYNC enabled by default, that's why we install it for smoother gaming experience.

# GameMode
It's a tool that can increase your system performance while playing games. You can use Lutris to enable `Feral Game Mode` option for better performance.

# DXVK
Windows uses something called DirectX. DirectX is like a tool game developers use to make Windows games but DirectX is a Windows exclusive.  There's something called Vulkan which is supported by most modern graphics cards and it's an alternative to DirectX. The good thing about Vulkan is that it's free and open source and works on Linux. That's why we use something called DXVK on Linux, It lets us convert DirectX 9, 10 or 11 functions into Vulkan functions that are supported by Linux in realtime. It's kinda like WINE but for DirectX instead of Windows apps. DXVK is installed by default on Lutris, always use the latest version of it.

# VKD3D
It's just like DXVK but for DirectX 12 games and apps.

# NVAPI
It's for RTX cards to use DLSS on Linux. Installed by default on Lutris.