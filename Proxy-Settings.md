If your Controller is behind some sort of proxy, you may need to configure those settings.

# .NET Full Framework on Windows
Proxy settings are stored in `net471\AppDynamics.Dexter.exe.config`.

Default setting is to use Windows system defaults (Internet Explorer\Settings\Connections):

```XML
    <system.net>  
        <defaultProxy enabled="true" useDefaultCredentials="true">
            <!--
            This proxy setting is for using whatever is in Internet Explorer
            -->
            <proxy usesystemdefault="true" />
        </defaultProxy>
    </system.net>  
```

If you want to run DEXTER through Fiddler locally, you can uncomment this:

```XML
    <system.net>  
        <defaultProxy enabled="true" useDefaultCredentials="true">
            <!--
            This proxy setting is for local Fiddler debugging
            -->
            <proxy proxyaddress="http://127.0.0.1:8888" />
        </defaultProxy>
    </system.net>
```

If you want to run DEXTER through real proxy you can uncomment this and edit your proxy settings:

```XML
    <system.net>  
        <defaultProxy enabled="true" useDefaultCredentials="true">
            <!--
            This proxy is for the authenticated proxy on your network
            -->
            <proxy proxyaddress="http://youruser:yourpassword@your.proxy.url.com:12345" />
        </defaultProxy>
    </system.net>
```

# .NET Core Framework on Windows on Mac
I am not sure how the proxy settings work here yet. I'll research and update this article