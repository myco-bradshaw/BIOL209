---
title: Clark VPN
icon: fas fa-shield-halved
order: 6
---

Off campus, you must connect to Clark's **VPN** before you can reach the cluster.

{% include vpn-diagram.html %}

## What is a VPN?

A *virtual private network* is an encrypted tunnel between your laptop and Clark's network. It gives you access to campus-only resources.

Clark's VPN app is called **GlobalProtect**, made by Palo Alto Networks. Clark faculty, staff and currently enrolled students can use it.

| Where you are | Need the VPN for the cluster? |
|---|---|
| On campus | No. Go straight to `ssh`. |
| Off campus | Yes. Connect to the VPN, then `ssh`. |

> **Install it at home, not in lab.** You have to be off campus to download, install and connect. If you can only do it on campus, contact the [ITS Help Desk](#getting-help).
{: .prompt-warning }

## Install it (once)

### Windows

1. In a browser, go to <https://vpn.clarku.edu>.
2. Log in with your **full Clark email address** and usual password. You may also be asked for multi-factor authentication (MFA).
3. Choose **Windows 64 bit GlobalProtect Agent**.
4. Open your Downloads folder and double-click the installer, usually called `GlobalProtect64.msi`.
5. Click **Next** through the prompts. The default settings are fine.
6. If Windows asks whether to allow the app to make changes to your device, click **Yes**.

> Laptops with an **ARM, Snapdragon or Qualcomm** processor, including some Surface models, need a different installer from the Help Desk. To check, open Start, type `System Information`, and look at the **Processor** line.
{: .prompt-warning }

### Mac

Clark documents only the Windows installer, so steps 3 to 5 follow Palo Alto's guide. Wording may vary by macOS version.

1. In a browser, go to <https://vpn.clarku.edu>.
2. Log in with your **full Clark email address** and usual password, plus MFA if asked.
3. Choose **Download Mac 32/64 bit GlobalProtect agent**.
4. Open the downloaded installer. Click **Continue** through the screens, then **Install**, and enter your Mac's own password when asked.
5. If macOS says something from GlobalProtect was blocked, open the Mac's security settings (**Privacy & Security**) and click **Allow**.

### Linux, phones and tablets

ITS doesn't officially support these, but they can work.

- **Linux:** get the installer from the [ITS SharePoint folder](https://clarkuedu.sharepoint.com/:f:/r/sites/SoftwareDistribution/Shared%20Documents/General/VPN?csf=1&web=1&e=Kes1cm) (Clark login needed). Use **`vpn2.clarku.edu`** as the portal address. That address is only for Linux.
- **Phones and tablets:** install only the official GlobalProtect app published by Palo Alto Networks.

## Log in (every time you're off campus)

1. Connect to the internet as usual.
2. Click the GlobalProtect globe icon.
   - **Windows:** click the **^** caret at the bottom right of the screen, then the gray globe.
   - **Mac:** it's in the menu bar at the top right of the screen.
3. Enter the portal address and click **Connect**:

   ```text
   vpn.clarku.edu
   ```

4. Enter your Clark **username** (not the full email address) and password, then click **Sign In**. You may not see this screen if you're already logged in.
5. Your browser may open and ask you to log in again. This time use your **full Clark email address** and password.
6. A window shows Clark's VPN policy. Read it and close it. You're connected.

> **Username or email?** The GlobalProtect app wants just your username. Web pages, including the download page, want your full Clark email address.
{: .prompt-tip }

## Then log in to the cluster

With the VPN connected, open a terminal and run:

```bash
ssh your_username@{{ site.data.cluster.login_address }}
```

If you're asked for your password, the VPN is working. See [The cluster]({{ '/cluster/' | relative_url }}) for what to do next.

### If ssh can't connect {#ssh-cant-connect}

| What you see | What it means |
|---|---|
| `Could not resolve hostname {{ site.data.cluster.login_address }}` | Your laptop can't look up the cluster's address. Either the VPN isn't connected, or it is and your laptop still isn't using Clark's address book. |
| Nothing happens, or `Connection timed out` | Your laptop can't reach the cluster. Off campus, the VPN probably isn't connected. |
| `The term 'ssh' is not recognized` (Windows) | The `ssh` program isn't installed. See [Installing ssh on Windows](#install-ssh-windows). |

For the first two, try these in order:

1. **Off campus:** open GlobalProtect and check that it says **Connected**. If it doesn't, [log in to the VPN](#log-in-every-time-youre-off-campus). **On campus:** check that you're on Clark's Wi-Fi, not a phone hotspot.
2. Check the spelling: `{{ site.data.cluster.login_address }}`.
3. **If the VPN is connected and you still see `Could not resolve hostname`,** use the cluster's numeric address instead of its name:

   ```bash
   ssh your_username@{{ site.data.cluster.login_ip }}
   ```

   `ssh` may ask again whether you trust the host, because it hasn't seen this address before. Type `yes`. You're on the same cluster, so everything else works the same.

> The number could change if ITS moves the cluster, so use the name when it works. To check the current number, connect to the VPN and run `nslookup {{ site.data.cluster.login_address }}`. It's the last `Address` line.
{: .prompt-tip }

If you still can't connect, send the [Help Desk](#getting-help) the exact error message and say whether you were on campus or on the VPN.

#### Installing ssh on Windows {#install-ssh-windows}

Most Windows 10 and 11 laptops already have it. If yours doesn't, open Start, type `Optional Features`, and open it. Choose **Add a feature** (or **View features**), search for **OpenSSH Client**, and install it. You don't need OpenSSH Server. Then open a new PowerShell window.

## Disconnect when you're done

Click the GlobalProtect icon and choose **Disconnect**. If you don't see it there, look in the app's **☰** menu.

Jobs you submitted with `sbatch` keep running on the cluster after you disconnect. An open `ssh` session won't survive, so save your work first.

## Troubleshooting

| Symptom | What to do |
|---|---|
| Won't connect on campus | That's expected: the VPN only works from off campus. Go straight to `ssh`. |
| Login not accepted | In the app, use only your username, not your email address. If that fails, try `clarku/your_username`. |
| `ssh` can't find or reach the cluster | See [If ssh can't connect](#ssh-cant-connect). |
| Windows service error | If you see `Could not connect to the GlobalProtect Service`, follow the steps below. |

**Restarting the GlobalProtect service on Windows**

1. Click Start, type `services.msc`, and choose **Run as administrator**.
2. Find **PanGPS**, right-click it, and choose **Start**.
3. Try connecting again.
4. If it won't start, check your processor as described under [Windows](#windows). An Intel or AMD laptop needs the 64-bit installer. For ARM, Snapdragon or Qualcomm, ask the Help Desk.

## Getting help

For VPN problems, contact the **ITS Help Desk**: <helpdesk@clarku.edu>, 508-793-7745, or in person at Academic Commons, Plaza Level.

Sources: Clark ITS [VPN page](https://www.clarku.edu/information-technology-services/virtual-private-network-vpn/) and [install and connect instructions](https://support.clarku.edu/support/solutions/articles/39000014656-VPN-Install-Connect), and Palo Alto's [GlobalProtect guide for macOS](https://docs.paloaltonetworks.com/globalprotect/user-guide/6-1/globalprotect-app-for-mac/download-and-install-the-globalprotect-app-for-mac), and Microsoft's [OpenSSH guide](https://learn.microsoft.com/windows-server/administration/openssh/openssh_install_firstuse). Checked December 2026.
