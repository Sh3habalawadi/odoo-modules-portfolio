# Odoo Modules Portfolio

Custom Odoo modules designed and built by **Shehab Alawadi**, Full-Stack Odoo Developer & Implementer.

> Source code is private. Personal and company details are hidden in the screenshots. A live demo is available on request.

## Modules

1. [Biometric Attendance & Payroll Integration](#1-biometric-attendance--payroll-integration)

---

## 1. Biometric Attendance & Payroll Integration

Built from scratch.

**Problem:** Fingerprint data was separate from HR and payroll, so late arrivals, absences, and missed punches had to be followed up manually.

**Solution:** An Odoo module that connects ZKTeco biometric devices to Attendance, Employees, and Payroll, then alerts employees and managers when something needs attention.

**Key features:**

- Device management: online status, authorization, and remote restart
- Fingerprint punches recorded in Odoo Attendance
- Automatic detection of late arrivals, early departures, absences, and missing check-outs
- Handling of single punches based on time of day
- Expected and actual times compared, with delay calculated in minutes
- Attendance results linked to payroll
- Notifications to employees for missed punches, delays, and absences, with alerts to their managers

**Built with:** Python, XML, PostgreSQL

### Attendance overview

![Attendance overview](images/biometric/overview.png)

### Device management

![Device management](images/biometric/device.png)

### Absences and delays

![Absences and delays](images/biometric/delays.png)

---

## Contact

[LinkedIn](https://www.linkedin.com/in/sh3hab)
