For security reasons, it is recommended that you run Apache as your user account. This is because Apache running as a service also gives all processes spawned by Apache, i.e. PHP, complete control of your system.

Some users may install Apache as a service in order to make it run at startup. This is still not recommended. Please see the revised installation instructions, as we have a new approach recommended to make Apache run at startup.

In order to disable the service, open XAMPP Control Panel and shutdown Apache. If there is a green checkmark on the service button next to Apache, click it in order to uninstall the service. This should then become a red X instead, which means that the service is uninstalled. You can then restart Apache.

![XAMPP Control Panel, green checkmark on the Apache service.](https://user-images.githubusercontent.com/99076687/213897757-b69fa01f-bdf4-4178-9644-b37048ed39ea.png)

After doing this, Apache should run under your own user account rather than SYSTEM, which should make Rehike more secure to use.