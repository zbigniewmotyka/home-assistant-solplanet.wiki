## 🐞 How to Enable Debug Logging for the Solplanet Integration in Home Assistant

To help diagnose issues with the **Solplanet** integration, you can enable debug logging directly from the Home Assistant user interface:

1. **Open Home Assistant** and go to **Settings** from the left-hand sidebar.

2. Navigate to **Devices & Services**.

3. In the **Integrations** tab, find the **Solplanet** integration and click on it.

4. On the Solplanet integration page, click the **“Enable debug logging”** button.  
   This will immediately start detailed logging for the integration.

5. Reproduce the issue or wait for the event you want to investigate.

6. When you're done, click **“Disable debug logging”** on the same page.

   > 📝 When debug logging is disabled, Home Assistant will automatically generate and **download a portion of the log file** containing relevant entries for the Solplanet integration. This file can be used for troubleshooting or shared with support if needed.

> 🔄 Debug logging is temporary and will automatically turn off after some time or after restarting Home Assistant.
