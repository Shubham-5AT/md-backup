---
order: 1
icon: lucide:FingerprintPattern:default
---
[https://royfish.dev/fingerprints-are-the-new-cookies](https://royfish.dev/fingerprints-are-the-new-cookies)

### **1. What is browser fingerprinting?**

Websites collect information about your device, such as:

GPU, CPU and RAM

Screen resolution

Browser and operating system

Installed fonts and extensions

Audio and graphics processing

Time zone and language

Combining these details creates a unique digital identity called a **browser fingerprint**.

### **2. Why is it dangerous?**

Websites can recognize you even after clearing cookies.

VPNs don't completely prevent tracking.

Companies can combine your browsing behaviour with personal information.

Your data can be used for targeted advertising, profiling and surveillance.

### **3. How does it work?**

The article demonstrates how JavaScript measures hardware and software characteristics using:

WebGL

Canvas

AudioContext

Navigator API

Time zone information

These measurements are combined and hashed to generate a consistent identity.

### **4. How can you protect yourself?**

| Browser         | Fingerprinting protection |
| --------------- | ------------------------- |
| Chrome          | Weak                      |
| Edge            | Weak                      |
| Firefox         | Moderate                  |
| Safari          | Better                    |
| Brave           | Strong                    |
| Tor Browser     | Strong                    |
| Mullvad Browser | Strong                    |

Two major protection techniques:

**Farbling:** Introduces small random changes to fingerprint data.

**Standardisation:** Makes all users' browser environments look similar.

### **Main takeaway**

**Cookies are no longer the only way websites track you. Your device itself can become your identity.**

The article recommends using Brave, Tor or Mullvad Browser for stronger fingerprinting protection and testing your browser at:

[https://coveryourtracks.eff.org/](https://coveryourtracks.eff.org/)
