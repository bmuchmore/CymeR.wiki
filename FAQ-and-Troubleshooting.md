**Do I need an internet connection to run CymeR?**  

To install CymeR, you need an internet connection. To run CymeR though, you mayor may not need an internet connection. While testing, I have found that Docker will not always start if there is not initially an internet connection. Please let me know if this is happening to you.  

**I am trying to run CymeR on Windows, and it looks like I will need to try and install it manually. How do I open ".sh" files to edit?**  

I recommend Notepad++  
https://notepad-plus-plus.org/download/v6.8.8.html  

Once installed, just right-click your file of interest, and you will see an option to open that file with Notepad++  

**I am trying to execute a ".sh" file in Ubuntu, but instead of launching, the file keeps opening in a text editor**  
 
See the following to change this default behaviour in Ubuntu:  
https://forums.opensuse.org/showthread.php/488797-Where-are-Preferences-settings-in-Nautilus  

**KNIME keeps throwing a "Execute failed: Java heap space" error or some other sort of memory related error**  

Under "7 - Miscellaneous", open the function "Open KNIME preferences file", and run the "Open text file node". This will automatically open up the KNIME preferences file. Find the line with "-Xmx1024m" (no quotes) and change it to whatever you want. For example, "-Xmx2024m" would double KNIME's available memory to two gigabytes. This could also be written as "-Xmx2G".  

**How do I enter a CymeR node to see the underlying code and workflow?**  

The easiest way is to hold "Ctrl" and double-click the node.  



