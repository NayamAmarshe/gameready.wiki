Ok, so I decided to write this because a lot of newbies struggle with Linux Gaming (I did too) so here's a post explaining everything in brief.

# Linux
Linux is the name of the kernel (the core of the OS) used in Linux-based operating systems/distributions.

# Wine
Wine is a compatibility layer which converts the system calls made by Windows apps into Linux system calls. This enables us to run Windows programs on Linux-based operating systems.

# Wine Prefix
A folder that contains Wine data and your installed Windows programs. Unless specified otherwise, it's usually found in your home directory and is hidden with the name `.wine`. That folder will contain a folder named `drive_c` that acts like a `C:\` drive. Wine lets you create and use as many prefixes as possible. Each prefix can have its own set of installed programs, dependencies and configuration. I personally just stick to the default prefix, it doesn't require any configuration and makes everything run smoothly.

# Wine Mono
Mono is a free and open-source implementation of the .NET Framework. Wine uses Mono to run Windows apps made with .NET Framework, as it cannot translate their instructions natively.

# Wine Gecko
Wine's version of Internet Explorer. Mostly used for programs that display an HTML page.

# Winetricks
A manager for Wine Prefixes (Wine folders). Allows you to install applications and libraries such as DirectX, Visual C++ and more. Can also launch Wine settings and uninstall apps in the prefix. Very handy utility.

# Lutris
Primarily a game manager that uses several technologies to run games. Lutris is not just used for Windows games but also for emulation and native Linux games. Lutris can help you run Windows games with different versions of Wine and you can easily switch between Wine versions for each game.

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