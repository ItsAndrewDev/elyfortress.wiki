This page contains information on how to Export your own FortressAPI JAR and how you can Import it in your Project.  
Time: ~5-10 Minutes  
Requirements: Internet access, Eclipse IDE

# Setting Up Eclipse IDE
_for Building/Exporting a **FortressAPI JAR**._  
Clone/Download the Repository from GitHub. { [Direct ZIP Download](https://github.com/ItsAndrewDev/elyfortress/archive/master.zip) }  
Extract (if you downloaded the ZIP) to a convenient folder.  
  
Open _**(reporoot)/fortressapi-eclipse**_ in _Eclipse IDE_.  
Import the Projects from the _Eclipse Workspace root_ if not found.  
  
Next, Right-Click on the **_fortressapi_** project and click on _Export_.  
<img src="https://github.com/ItsAndrewDev/elyfortress/assets/150041284/21bdf362-cb0a-47f8-9590-24edab45fecb" alt="drawing" width="300"/>
  
Select _Java --> **JAR file**_.  
<img src="https://github.com/ItsAndrewDev/elyfortress/assets/150041284/e0d019c1-f136-42c3-ab2b-a39eff65cd6e" alt="drawing" width="400"/>
  
Deselect _.classpath_ and _.project_. Only select _src_.  
<img src="https://github.com/ItsAndrewDev/elyfortress/assets/150041284/a79776b8-5d4e-4ae8-b4cd-c0b8c5375eff" alt="drawing" width="400"/>
  
Choose an export directory and click _**Finish**_.  
  
## Using the Exported JAR in your own Project
Now that you've obtained the latest _FortressAPI JAR_, you can import it in your Project as an _External Library_.  
Right-Click your Project in Eclipse and click on _**Add External Archives**_ in _Build Path_.  
<img src="https://github.com/ItsAndrewDev/elyfortress/assets/150041284/2501aff3-075d-4749-baf9-1d58ed0a6746" alt="drawing" width="400"/>  
  
Navigate to and choose your _FortressAPI **JAR**_, regardless of whether you downloaded it or Built/Exported it yourself.  
Click on _Open_, and you can now use _FortressAPI_ in your Project.  
  
FortressAPI also depends on [_JSON.simple_](https://code.google.com/archive/p/json-simple/) to work.  
You may download [_json-simple-1.1.1.jar_](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/json-simple/json-simple-1.1.1.jar) \(the latest version\) from the link and _Import_ it as well.  
Do note that JSON.simple is licensed under the [_Apache License 2.0_](http://www.apache.org/licenses/LICENSE-2.0), unlike _FortressAPI_ which is under the _Bastion GLP (v1.05)_.  