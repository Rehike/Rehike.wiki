Using Rehike on `127.0.0.1` is less than ideal. Video playback won't even work out without a browser extension to disable CORS!

So the fix is to just get it onto `www.youtube.com`. This will let you play videos normally and do other cool things like log in.

Getting Rehike to work is a bit of a challenge, since you basically have to man-in-the-middle attack yourself in order to override the server. Sometimes, it isn't possible to use Rehike via the hosts file method, in which case there are some alternative methods that can be used.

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