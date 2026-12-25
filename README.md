🛡️ AyhanOS

AyhanOS is a lightweight, security-focused, Linux-based operating system designed for developers, security enthusiasts, and users who value privacy, flexibility, and system control.

«Development Status: Early development. Optimized primarily for QEMU and virtualized environments.»

🚀 Key Features

- AppArmor Security: Mandatory Access Control (MAC) support for application confinement and access restrictions.
- SELinux Support: Linux Security Module integration for advanced mandatory access control.
- AyhanGuard Firewall: A custom network security component designed to provide additional traffic filtering and protection.
- Thermal Protection: Hardware temperature monitoring with configurable thermal protection policies.
- Ultra-Lightweight: Designed to operate efficiently in resource-constrained virtual machines.
- Static Binaries: Selected core utilities are statically compiled to reduce runtime library dependencies.
- Privacy-Focused: No built-in telemetry or unnecessary tracking services.

🏗️ Architecture

- Kernel: Linux 6.18.2-based custom kernel.
- Init System: Custom POSIX-oriented init implementation.
- Security: AppArmor and SELinux support, subject to configuration and policy availability.
- Firewall: AyhanGuard custom network security component.
- Virtualization: QEMU-focused development and testing.
- Package Manager: Custom package manager (planned).

📥 Download & Installation

AyhanOS Kernel v2 is publicly available in the GitHub Releases section.

Current Architecture Warning:

⚠️ AyhanOS Kernel v2 is compiled for x86-32 (i686).

Compatibility with x86-64 (AMD64) environments has not been verified. Use an x86-32-compatible environment.

QEMU

See the release documentation for the appropriate kernel image, disk image, and boot configuration.

🗄️ The AyhanOS Archive

We believe in preserving the development history of AyhanOS.

Our goal is to maintain an archive of previous releases and important development milestones.

Archived versions are retained as historical project records whenever possible.

🤝 Contributing

Contributions, testing, bug reports, and technical feedback are welcome.

Please read "CONTRIBUTING.md" before submitting contributions.

⚠️ Important Notice

AyhanOS is primarily developed and tested for QEMU and virtualized environments.

Bare-metal hardware compatibility is not guaranteed. Production deployment is not recommended until appropriate hardware compatibility, security, and stability testing has been completed.

📜 License

AyhanOS is distributed under the GNU General Public License, version 2.0.

See the "LICENSE" file for the exact licensing terms and applicable component licenses.

---

Built with ❤️ by AyhanDevloper.
