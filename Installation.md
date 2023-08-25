# Automatic installation

Currently, there are no solutions to automatically install Rehike. **Rehike is still in active development, and should be considered "use at your own risk" at the moment.**

# Manual installation

Manual installation entails installing of the prerequisites in order to set up your own Rehike development environment.

Although Rehike has tried hard to maintain minimal dependencies, this may change in the future as the scope of the project broadens. For example, we may introduce additional technologies in order to compile certain source code.

## Prerequisites

**The current prerequisites in order to install Rehike are:**

- Windows 7 (64-bit) or later, or equivalences for other operating systems.
    - As nice as it would be to support a 21 year old operating system, unfortunately the PHP runtime itself has imposed this limit upon us.
        - That being said, you can use Rehike on older operating systems by hosting the server on a newer operating system, either on another computer or within a virtual machine.
    - Windows Vista with the [Extended Kernel](https://ximonite.com/win32/) may work too, but it has not been tested.
- PHP 8.0 or greater
    - **For the layman, [XAMPP](https://www.apachefriends.org/index.html) is the preferred easy solution for Windows environments.**
        - [*Jump to the installation instructions*](#installing-xampp)
    - If you're using Linux, the default PHP distribution in your package manager may not come with all of the required extensions. Currently, we are aware that the [DOMDocument extension](https://www.php.net/manual/en/dom.setup.php) is not installed by default.
- A method to proxy Rehike to `www.youtube.com`.
    - The recommended method is to use the operating system's hosts file. This does not have external prerequisites other the the certificate files, and is detailed under here.
    - [If you have difficulties with that, some alternative methods are detailed here](#alternate-proxy-methods)

Other recommended software that aren't required to run Rehike:

- For Windows and macOS users, the recommended way of managing versions is via Git. Unlike Linux, you will have to manually install it manually.

## Installing XAMPP

The first application you will want to install is XAMPP. This is an Apache Webserver distribution (along with a few other components), which will run the Rehike server.

### [Download XAMPP](https://www.apachefriends.org/index.html)

For Rehike, only the following XAMPP components are required. You may install all of them, especially if you wish to use the development environment for anything else, but otherwise you can disable everything else:

![XAMPP components](https://user-images.githubusercontent.com/99076687/196430224-f3182c00-cf6a-413f-894d-f3af8d7fc676.png)

After, you have installed XAMPP, open the program called "XAMPP Control Panel" and you should see the following interface:

![Initial XAMPP interface, dictating installation by clicking the start button in the interface.](https://user-images.githubusercontent.com/99076687/213895524-2d600eef-3b2a-418c-a73a-7f5297dbd7d3.png)

Click the buttons in the order presented in the image in order to set up the Apache Webserver component.

### **⚠️ WARNING ⚠️**

**Do NOT install Apache as a service by clicking the checkbox in XAMPP Control Panel.** Although this may seem tempting as it makes Apache run at startup, it also introduces a security risk as this runs as `NT AUTHORITY\SYSTEM`, which gives Rehike the permission to do whatever it wants. This also means that malware can rely on Apache being a service and any possible bugs in Rehike (or other PHP scripts that can be accessed) to take complete control of your system.

Instead, follow the the next section for the right way to make Apache run at startup.

### Making Apache run at startup on Windows

The correct way to do this is to make it run under your own user account. Windows provides an easy way to make programs run at startup.

Simply open Run (Windows+R) and type `shell:startup`.

![The Windows Run prompt which is told to open "shell:startup" in Windows Explorer.](https://user-images.githubusercontent.com/99076687/213895795-488ef391-02bc-45f2-b75c-79ae1895ae7c.png)

In this folder, [download OpenApache.vbs](https://cdn.discordapp.com/attachments/951981639880294504/1066526418428776498/OpenApache.vbs) and move it into here.

![OpenApache.vbs in the Startup folder.](https://user-images.githubusercontent.com/99076687/213896193-7d5709c2-200a-4f7f-b8ba-eb535bdcaa9e.png)

And now Rehike should work at startup just as you'd hope.

### ⚠️ Problem notice!! ⚠️

You may encounter issues with the Apache server not starting.

This is most likely caused by another program somewhere taking up ports 80 or 443, which are the standard HTTP ports.

The most infamous culprits are:

- **Skype**
    - Sorry, but you are shit out of luck. Complain to Microsoft, uninstall Skype, or change the Apache port. Skype used to allow changing this on older versions, but [the option is removed as of Skype 8](https://answers.microsoft.com/en-us/skype/forum/all/skype-87-change-port-80-to-other/9e61d5ec-1901-4a42-a284-db69b6644045).
- **VMware Workstation**
    - This may also occur on other VMware products, such as VMware Player.
    - If you are using **VMware Workstation 16.0** *specifically*, you will not be able to change the port. They readded the option in 16.1, although I'm not sure the update policy or if you would need to relicense it.
    - Otherwise, the port can be trivially changed in the VMware options by going to `Edit -> Preferences -> Shared VMs`, where you need to change the port to something other than 443.

[The other way to fix this is changing the Apache ports to something other than 80 and 443.](https://stackoverflow.com/a/21914920) If you do this, you will be unable to forward Rehike via hostsfile, and you will have to manually specify the port in the URL.

## Setting up Rehike

Within the XAMPP installation (default: `C:\xampp`), there should be a folder inside called `htdocs`. This contains all the PHP code to be executed when you request the server.

For a simple installation, you can simply replace the contents of this folder with the contents of a Rehike download.
***This is highly discouraged. Use Git if possible.***

To install with the Git CLI:

```
cd C:\xampp
rmdir htdocs
git clone https://github.com/Rehike/Rehike htdocs
```

Now you should be able to go to `localhost` and see Rehike.

### macOS/Linux file permission error

If you get any error relating to files, run `chmod -R 777 <dir>` where `<dir>` is your XAMPP htdocs directory. This is `/Applications/XAMPP/xamppfiles/htdocs` and `/opt/lampp/htdocs` on macOS and Linux by default, respectively.

### Branches!

As Rehike is in active development, certain features are only being worked on in a single dedicated branch, which will then be merged with the main one once the feature is determined to be complete enough.

The currently recommended branch is `master`.

You can take a look at the branches on the GitHub website, on the left side of the main repository page. On Git CLI, you can list all branches by simply typing `git branch`.

Switching to another branch on the GitHub website just means downloading the ZIP after clicking its link. With Git CLI, you can type `git switch <branch name>`.

If you downloaded Git, you also get the fun of being able to play Frankenstein with them! (Though you may to go in and change code conflicts if they arise...)

```
git merge <other branch name>
```

Once you've gotten to this point, you can test out if Rehike works by visiting `127.0.0.1` in your web browser. If you get a YouTube page, then Rehike is working.

# Proxying Rehike via Hosts File

You will need to download these self-signed certificates. These are used to sign the traffic Rehike produces so that your browser recognises it as regular YouTube traffic.

  - [Apache certificates](https://cdn.discordapp.com/attachments/1044381225114144780/1050932441264693278/apache_conf_ssl.zip)
  - [Browser certificate](https://cdn.discordapp.com/attachments/1044381225114144780/1050932441549918300/rehike_master_cert.pem)

## Apache certificates

This download contains a zipped folder with three subdirectories. You can extract them anywhere, but it's good to put them with your Apache install. The recommended destinations are:

  - `C:\xampp\apache\conf` (Windows); replace the existing files.
  - `/opt/lampp/etc` (Linux); replace the existing files.
  - `/Applications/XAMPP/xamppfiles/etc` (macOS with XAMPP); replace the existing files.

But any destination will work as long as Apache can read them.

## Setting up the Rehike server

Go to the following file:
 - `C:\xampp\apache\conf\extra\httpd-vhosts.conf` (Windows)
 - `/opt/lampp/etc/extra/httpd-vhosts.conf` (Linux)
 - `/Applications/XAMPP/xamppfiles/etc/extra/httpd-vhosts.conf` (macOS with XAMPP)

...and add the following definition to the end of it:
```xml
<VirtualHost 127.0.0.1:443>
   ServerName www.youtube.com
   DocumentRoot "C:/xampp/htdocs"
   SSLEngine on
   SSLCertificateFile "conf/ssl.crt/server.crt"
   SSLCertificateKeyFile "conf/ssl.key/server.key"
   <Directory "C:/xampp/htdocs">
      AllowOverride All
      Require all granted
   </Directory>
</VirtualHost>
```
Obviously, repoint file paths as needed. Linux users will probably have `/opt/lampp/htdocs` as their document root instead.

**After editing your hosts file, you must restart Apache for the changes to take place**. Open XAMPP Control Panel and click the stop button for Apache, and then click start after it shuts down.

## Setting up the native redirection

The final step is getting the operating system to redirect Rehike on its own.

Go to the following file:

  - `C:\Windows\System32\drivers\etc\hosts` (you must open notepad as administrator)
  - `/etc/hosts` (`sudo nano`, etc.)

This file is responsible for manually defining DNS resolutions, but you don't really need to know the technicalities. Just add the following line:
```
127.0.0.1 www.youtube.com
```
After doing so, you may have to clear DNS cache or restart your computer (this is the case on Windows versions prior to 7 and probably some Linux versions). 

## Success?

Following these steps, you should successfully load Rehike without the use of any proxy/middleware.

Right now, you're kinda stuck with Rehike until you comment out the line in the hosts file again. You can bypass Rehike for a single tab by appending the URL parameter `?enable_polymer=1` to it.

## Known limitations

Although it's advised to host Rehike on ports 80 and 443, some programs (particularly on Windows) hijack these ports for their own bullshit and will prevent Apache from starting. However, using a proxy allows you to change the Apache ports and forward YouTube to a non-standard port. This will not work with this approach using hosts file, since it just manages name to IP address resolution.

The simple solution is to stop using Skype, since it has no excuse to hijack :80 and :443 anyway.

## Problems?

I tried to write these instructions in the friendliest manner that came to me, however you can't always be perfect.

Recheck your steps - you probably forgot something. Here are some examples of issues:

### I get nothing - page completely fails to load

The most likely cause of YouTube not responding at all, as if the website doesn't exist, is Apache not running. Try starting Apache and trying again.

### YouTube loads for me, but I don't get Rehike

This may be an alternate symptom of any of the mistakes you could make. Verify that Apache is running, that SSL is set up properly, that the definition is in hosts file, that the OS isn't caching DNS resolves, and that the browser isn't loading from cache (Ctrl+F5).

To refresh your DNS cache, run the following command:

  - `ipconfig /flushdns` (Windows)
  - `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` (macOS)
  - Linux instructions are case-specific; look up instructions for your distribution and configuration.

### I get a certificate error in my browser

This is caused by an improper SSL configuration. Verify that the browser has the Rehike master certificate installed in your browser as an authority (it should be called "www.youtube.com" and be issued by "Taniko Yamamoto"), and that Apache is configured to use the corresponding SSL certificates.

### yt-dlp won't download anything from YouTube

Pass the `--no-check-certificates` argument. This is because yt-dlp has its own certificate validation process that ignores the OS-wide one.

# Importing the certificate

## Into your system

While importing the Rehike certificate into your browser should work fine mostly, certain other applications which use Electron or similar frameworks and embed YouTube content (Discord, Steam, etc.) will not pick up this certificate. For this reason, we recommend installing the certificate system-wide (or in the case of Windows, for your current user).

### Windows

Run `certmgr.msc`, and open the context menu of `Trusted Root Certification Authorities`. Hover over `All Tasks`, and select `Import...`.

![Import...](https://user-images.githubusercontent.com/44238627/233820171-ecf03189-7ab2-4795-a637-b07acc84d0ae.png)

Click `Next` once, and then click `Browse...` to the right of the `File name` text box. Change the file type filter on the bottom right to `All Files (*.*)`. This is because while Windows supports `.pem` certificates, it is missing from this dialog box for an unknown reason. Locate `rehike_master_cert.pem` and choose it.

If you haven't downloaded this file, download it from the `Browser certificate` link [here](#proxying-rehike-via-hosts-file).

![All Files (*.*)](https://user-images.githubusercontent.com/44238627/233820281-02f1f810-c0ec-4f0b-a0dd-3742fd2576e9.png)

Now, click through the rest of the wizard, and accept any warnings that pop up along the way. If you get a message box that says "The import was successful.", you've successfully installed the certificate.

![The import was successful.](https://user-images.githubusercontent.com/44238627/233820350-2d04d828-7f03-489c-86a0-958fca491a0c.png)

## Into your browser

Sometimes, a system-wide certificate install won't apply to your browser (especially in the case of older Firefox). This is a general guide on how to install an SSL certificate into your browser. For this section, both screenshots from Chrome and Firefox will be demonstrated, although this should generally work for other browsers too.

On Firefox, the certificate manager can be opened by a button near the bottom of the "Privacy & Security" tab at `about:preferences#privacy`.

![At the bottom of the "Privacy & Security" tab, under the "Certificates" section, click the "View Certificates" button.](https://user-images.githubusercontent.com/99076687/196430198-01c9be38-33c8-4f2b-be51-dc2bfeef12ba.png)

On Chrome, it appears behind two pages. First, go to the "Privacy and security" tab and find the "Security" link. Then scroll to the bottom of that and click "Manage certificates".

![On the "Privacy and Security" tab, near the bottom, click the "Security" link to be taken to the next page.](https://user-images.githubusercontent.com/99076687/196430088-38547f2b-6ea4-42b4-82f8-e9df0d27eb17.png)

![Then open the "Manage certificates" popup using the button at the bottom of that page.](https://user-images.githubusercontent.com/99076687/196430098-7d9081cf-3761-4655-b643-db517a5c1c23.png)

After that, you want to go to the "authorities" tab and import the SSL certificate file into there. **If it asks you what you're using it for, tick all boxes and continue.**

![Firefox's certificate manager. On the "Authorities" tab, you want to import it here.](https://user-images.githubusercontent.com/99076687/196430193-8ea17cd0-9696-4158-832d-ffdb3896d401.png)
![Chrome's certificate manager. On the "Trusted Root Certification Authorities" tab, you want to import it here.](https://user-images.githubusercontent.com/99076687/196430067-f574a79b-d282-42df-984b-5069b8beb4ad.png)

# Alternate proxy methods

Some users may have trouble with our recommended technique of using the hostsfile, so here are alternative methods of installation.

Using Rehike on `127.0.0.1` is less than ideal. Video playback won't even work out without a browser extension to disable CORS!

So the fix is to just get it onto `www.youtube.com`. This will let you play videos normally and do other cool things like log in.

## Using Fiddler (Windows only)

Fiddler is a proxy program that allows you to do just this. Unfortunately, it is .NET-based and therefore only works on Windows. Still, it is a good alternative method, and one that we used early on in development of Rehike.

### [Download Fiddler](https://www.telerik.com/fiddler/fiddler-classic)

The installer site has some really annoying design to it that makes Fiddler seem like a paid software, but fortunately it is free.

Just enter some fake information like this on it and it will let you by no problem.

![Fuck the Fiddler website. It doesn't ask you for any email verification, so you don't need to provide that authentically. Just lie about everything.](https://user-images.githubusercontent.com/99076687/196430172-a13c9008-40c8-4a64-a47f-a0dfac9350cb.png)

Once you have Fiddler, install it like any other program.

Then you'll get scared by seeing its UI. It is quite a mess, but Fiddler is actually fairly user-friendly for this type of software. So here are the steps you'll need to take to get everything working.

**You can ignore that initial popup you'll get when opening the program, that talks only about getting it working with UWP programs.**

You'll want to open the options panel first, and then enable SSL certificates within the program.

![Open Tools -> Options in the Fiddler menubar](https://user-images.githubusercontent.com/99076687/196430144-1901b5f7-c8c7-460e-ab3d-de059b2a05ee.png)

![In the "Options" window, under the "HTTPS" tab, check "Capture HTTPs CONNECTs" and "Decrypt HTTPS traffic" checkboxes.](https://user-images.githubusercontent.com/99076687/196430184-a1547357-7332-4cf5-8452-29615ed62ade.png)

Once you're done with this step, you'll want to set up an AutoResponder rule. Set up the AutoResponder per the screenshot:

![Under the "AutoResponder" tab on the right pane, click the checkboxes that say "Enable rules" and "Unmatched requests passthrough", and then click the "Add rule button".](https://user-images.githubusercontent.com/99076687/196430112-04958bdd-4a3b-4a41-a0c1-c2109a444246.png)

In the Rule Editor, fill out the top and bottom fields with the following, respectively:

```
REGEX:^https://www.youtube.com/(.*)
```
```
http://127.0.0.1/$1
```

Make sure to hit save!

After this task is done, you can attempt visiting `www.youtube.com`. You should see the old YouTube layout appear, but if you don't, common problems are detailed below.

### ⚠️ Problem notice!! ⚠️

If you're seeing the *new layout*, then your browser's traffic is likely not running through Fiddler at all. Try restarting your browser completely, and if the issue persists, look up details on how to proxy traffic on that browser. **This issue can also be indicative of the following issue, especially on Firefox-based browsers.**

If you see a screen like this one, mentioning a **security error** and not letting you through, then you will need to manually install an SSL certificate.

![A notice thrown by the browser in lieu of the page warning about a possible security breach.](https://user-images.githubusercontent.com/99076687/196430210-7d504031-e5a6-4ba8-ad04-00a1e4483265.png)

### About automatic certificate installation

Fiddler attempts to automatically install the SSL certificates in order to hijack local resolution of YouTube's domain.

For what we've observed, this seems to usually work fine for all mainline browsers: standard/ESR Firefox, and Google Chrome, specifically. It doesn't seem to be able to automatically install certificates for any other browser.

### How to manually install certificates (fixing the security error)

Firstly, you will need to open the Fiddler options (Tools -> Options) once again. Go back to the HTTPS tab and follow the instructions in the screenshot:

![In the Fiddler HTTPS tab, open the "Actions" menu and click "Reset All Certificates", and then open it again and click "Export Root Certificate to Desktop".](https://user-images.githubusercontent.com/99076687/196430129-6b359659-f7f5-4bb6-ade1-2bf1535b4ced.png)

For safe measure, it's recommended that you invalidate the previous certificates used by clicking "Reset All Certificates" first. Then you want to export the certificate to your desktop in order to install it in your browser.

[Then, please read this section for more details. You'll need to in order to know how to install it into your browser, for example.](#ssl-certificate-installation)

### Optimising Fiddler & more!

When you first open Fiddler, it will use very little RAM (especially in comparison to similar programs, such as Charles). However, over time, it will grow in size to become *several gigabytes* as it will store every request it can pick up. **You probably don't want this.**

The first mitigation is to limit the number of requests stored. This can be done with a simple dropdown switch in the Fiddler GUI:

![The dropdown menu in the middle of the top row of the Fiddler GUI, labelled "Keep: <number> sessions".](https://user-images.githubusercontent.com/99076687/196430161-89a804ff-cba5-4a7b-b257-649ab2f40856.png)

It's recommended to limit this to only 100 sessions, since you aren't using Fiddler for its intended development purposes.

**And the extreme solution:** Change Fiddler's script to keep it at a minimum at all times! In the "FiddlerScript" tab on the right pane, search for the following function and add the mentioned code:
```ts
static function OnBeforeResponse(oSession: Session) {
    if (m_Hide304s && oSession.responseCode == 304) {
        oSession["ui-hide"] = "true";
    }
    
    // Add this code to the end of the function:
    try {
        UI.actRemoveAllSessions();
    }
    catch (e) {}
}
```

And finally, if you don't want the Fiddler icon to appear in your taskbar at all times, you don't have to have it there! Just press `CTRL + M` while Fiddler is focused and it will minimise to the system tray.

## Using mitmproxy (Windows, Linux, and macOS)

If you're using Linux or macOS, mitmproxy is the recommended alternative solution. It is based on Python, so you may need to additionally install that as a prerequisite.

### [Installation instructions on their website](https://docs.mitmproxy.org/stable/overview-installation/)

For Rehike-specific use, you want to set up a script like this. Copy/paste this and replace information if needed:

```py
import mitmproxy.http
        
class RehikeMitmproxyRedirecter:
    def __init__(self):
        print("Using Rehike Redirecter.")
    
    def request(self, flow: mitmproxy.http.HTTPFlow):
        if "www.youtube.com" in flow.request.pretty_host:
            flow.request.host = "127.0.0.1"
            flow.request.port = 80
            flow.request.scheme = "http"
    
addons = [ RehikeMitmproxyRedirecter() ]
```

At least from our testing on Windows, mitmproxy is known to cause issues with some WebSocket traffic, such as uploading images to Discord chats. In order to correct this, the following launch command must be used:

```
mitmproxy -s <your redirecter script>.py --no-http2 --tcp \!\(www.youtube.com\)
```