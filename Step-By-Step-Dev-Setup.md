This is a step-by-step guide for setting yourself up for development from 100% scratch. It is assumed that the only thing you have installed is an OS.

1. Fork the Github repository ("Fork" in the top right).
1. Download IntelliJ Community Edition
2. Install it
3. On the Welcome screen, select "Plugins" and make sure that the following plugins are installed (they should be installed by default):
    - Maven
    - Git
    - Github
    - TestNG
3. On the Welcome screen, select "Projects" and then "Get from VCS"
4. On the left, select "GitHub" and log in.
5. Select the event-trigger project.
6. Click "Clone"
7. If you see a warning in the bottom left, click it and install Git when asked, and then repeat the last few steps.
8. Click "Trust Project" unless you don't trust me.
9. In the file browser on the left, right click "pom.xml" and select "Add as Maven project"
9. In the top right toolbar, there will be a dropdown with some pre-configured launch options. Try selecting "GuiLaunch" from the list, then click the play button next to it. 
10. If you get a warning that "The SDK is not specified for modules" with a link to "Configure...". Click the link.
    - In the "SDK" dropdown, select Add SDK > Download JDK... and choose Version 17, Vendor Azul Zulu Community.
    - Select "17" as the language level.
    - Click OK.
11. If it launches, but you immediately get an error, in the dropdown where you selected GuiLaunch, edit it, and switch the '-cp' or "Use classpath of module" setting to `launcher`.
14. If you are asked about shared indexes, select "always download".
14. When the download and indexing is complete, the play button should now correctly launch the GUI. If the play button is not enabled, click the hammer button to the left. If that still doesn't work, restart IntelliJ.
15. If you do not have ACT open, it is normal to see websocket-related warnings since it won't be able to connect to ACT. To see dummy data, in the dropdown, select "GuiWithTestData" instead of "GuiLaunch".
16. If you want to launch with the rough equivalent of browser dev tools, select "GuiLaunchSwexp".