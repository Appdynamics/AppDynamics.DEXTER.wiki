If your Controller is behind some sort of proxy, you may need to configure those settings.

# .NET Full Framework on Windows
Proxy settings are stored in `net471\AppDynamics.Dexter.exe.config'.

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