# Java and MegaMek

**Last updated:** November 2026

> **Using the MegaMek Launcher?** Its installers come with Java built in, so you can skip this page. See [[Release Types: Core and Experimental|Milestone-Releases]]. This page is for anyone installing Java themselves.

## TL;DR

- **50.x** → requires Java 17 (LTS) or newer
- **51.00 and later** → requires Java 21 (LTS)
- **Recommended:** Use the MegaMek Launcher, or install **[Java 21 LTS via Adoptium Temurin](https://adoptium.net/temurin/releases?version=21&os=any&arch=any)** yourself

---

## A Note on Adoptium Temurin

Adoptium Temurin **is Java.** It's the free, open-source build maintained by the Eclipse Foundation — the same OpenJDK source as Oracle's, just packaged without the commercial license attached.

When this wiki says "install Java," we mean Temurin.

---

## Java Version Compatibility

| MegaMek Version | Required Java | Java Released | Adoptium Support Through |
| --- | --- | --- | --- |
| **50.x** | Java 17 (LTS) or newer | Sep 2021 | At least Oct 2027 |
| **51.00+** (current) | Java 21 (LTS) | Sep 2023 | At least Oct 2029 |

## Java 25

Java 25 LTS was released September 2025. We are **currently testing it** but it is **not officially supported yet**. Stick with **Java 21 LTS** for now.

---

## 32-bit Windows Users

32-bit Windows can only run Java 17 — Java 21 dropped 32-bit support entirely.

**This means 32-bit Windows users are limited to the 50.x line.** 51.00 and later need Java 21. If you have the option to move to 64-bit Windows, this is a good time to plan that upgrade.

---

## Checking Your Installed Java Version

Not sure what's installed? See **[How to Check the Installed Java Version](https://github.com/MegaMek/megamek/wiki/How-to-Check-the-Installed-Java-Version)**.

---

## How to Install Java

The MegaMek Launcher installers come with Java built in. To install Java yourself, the current step-by-step installation guide (Windows + Mac, with screenshots) lives on the main MegaMek website:

→ **[megamek.org Installation Guide](https://megamek.org/wiki/first_campaign_mhq_installation.html)**

---

## Legacy Version Information

The following Java versions are no longer supported by any current MegaMek release. They are retained here for historical reference only. **If you are running any of these older MegaMek versions, please update to the current Core release.**

| MegaMek Version | Java | Status |
| --- | --- | --- |
| 0.49.11 to 0.49.x | Java 17 (LTS) | No longer maintained |
| 0.49.0 to 0.49.10 | Java 11 (LTS) | No longer maintained |
| 0.48.0-Stable | Java 8 (LTS) | No longer maintained |