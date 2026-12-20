Lab 5: EXAMINING THE REGISTRY

Lê Nguyễn Thiện Nhân – CE191589

Please take screenshots of “Create a restore point”, OS version, Time Zone, User Account as evidence. Ensure that the name/account matches your information.

<img src="assets/frs_lab5_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:5.0625in" />

OS VERSION

<img src="assets/frs_lab5_lenguyenthiennhan/media/image2.png" style="width:6.5in;height:6.57431in" />

TIME ZONE

<img src="assets/frs_lab5_lenguyenthiennhan/media/image3.png" style="width:6.39784in;height:5.55347in" />

USER ACCOUNT

<img src="assets/frs_lab5_lenguyenthiennhan/media/image4.png" style="width:5.33271in;height:4.53264in" />

Explain the differences between ActiveTimeBias, Bias, and DaylightBias in the Windows Registry?

In the Windows Registry, the values **ActiveTimeBias**, **Bias**, and **DaylightBias** are related to time zone settings and daylight saving time (DST) adjustments. These values are stored in the registry under: *HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation*

Here's what each one represents:

1.  **Bias**

    - Represents the **base offset** in minutes between **UTC (Coordinated Universal Time)** and the local time zone.

    - It is always a **positive integer**, even for time zones west of UTC (e.g., UTC-5 will be stored as 300 minutes).

    - Example: If your time zone is UTC-5, the Bias value will be 300 (5 hours \* 60 minutes).

2.  **DaylightBias**

    - Represents the **additional adjustment** applied when daylight saving time (DST) is active.

    - Typically, this value is -60 (indicating a shift of one hour forward for DST).

    - If the time zone does not observe daylight saving time, this value is 0.

3.  **ActiveTimeBias**

    - Represents the **current time zone bias**, considering whether daylight saving time is in effect.

    - If DST is active: ActiveTimeBias = Bias + DaylightBias

    - If DST is **not** active: ActiveTimeBias = Bias

    - This value is useful for determining the system’s actual offset from UTC at any given moment.

You need to find at least two more pieces of information with forensic value in the Windows Registry. Please explain.

1.  User Activity Tracking

> \+ Recent Documents & Opened Files
>
> HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
>
> <img src="assets/frs_lab5_lenguyenthiennhan/media/image5.png" style="width:6.77445in;height:3.80903in" />

Run Commands History

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU

-Records commands executed via the Run dialog (Win + R).

-Useful for identifying executed scripts, remote access tools, and reconnaissance commands.

<img src="assets/frs_lab5_lenguyenthiennhan/media/image6.png" style="width:6.5in;height:3.20903in" />

Gpedit.msc

Firewall.cpl

