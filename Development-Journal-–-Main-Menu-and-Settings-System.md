# ((*1. Initial Setup and Main Menu*))

I began by opening the supplied Unity 6 project and examining the existing main menu template. I explored the Hierarchy, Canvas and UI components to understand how the interface had been organised and how its different elements were connected.
The first issue I encountered was that some of the menu buttons were not responding correctly when clicked. Although the buttons were visible, their interactions were not working as expected. This meant I needed to investigate the existing UI setup before adding any new functionality.
To troubleshoot this, I checked the EventSystem, Canvas Graphic Raycaster, Button components and their OnClick events. I also examined the Raycast Target settings on the UI elements to identify anything that could be interfering with mouse interaction.
I learned that Unity UI buttons rely on several components working together. The EventSystem processes user input, while the Graphic Raycaster detects interactions with UI elements on the Canvas. If these are not configured correctly, buttons may appear functional but fail to respond to clicks.
After investigating and correcting the setup, I successfully resolved the interaction problems. The main menu buttons then responded correctly when clicked, allowing me to move on to developing the settings system.

<img width="536" height="253" alt="Screenshot 2026-11-04 172941" src="https://github.com/user-attachments/assets/9b8ff820-1666-489f-92e3-71d6cdb6d247" />

<img width="341" height="311" alt="MenuManager" src="https://github.com/user-attachments/assets/42a00c85-09b9-4d16-8dca-93eb6db4f5c5" />
# # 
<img width="512" height="227" alt="HoldingScreen" src="https://github.com/user-attachments/assets/5b4127da-4a5f-40d4-a232-13e5cb33ca9e" />

<img width="504" height="1304" alt="IMG_4496" src="https://github.com/user-attachments/assets/d75c0ddf-9ea6-426a-ad0f-5cabef8a0a17" />



# ((*2. Settings Scene and Navigation*))

After getting the main menu working, I moved on to the Settings Scene. I organised the interface into four sections: Graphics, Audio, Controls and Accessibility.
I used a GameObject called Switcher to organise the different settings panels. This allowed me to keep the settings categories within one scene rather than creating separate scenes for each category. I felt this was a more organised approach because the player can switch between categories without needing to load another scene each time.
To manage the navigation, I created a C# script called SettingsMenuController.
The script contains four navigation methods:
ShowGraphics()
ShowAudio()
ShowControls()
ShowAccessibility()
I also created a method that activates the selected panel and hides the others. This prevents multiple settings categories from appearing simultaneously and makes the interface easier to navigate.
I attached the script to the Switcher GameObject and assigned the panel references through the Unity Inspector. This allowed me to connect the existing UI objects to the script without having to find them manually through code.
I tested the navigation in Play mode and confirmed that all four sections could be accessed successfully. This showed that the panel switching system was working as intended.

<img width="584" height="275" alt="Screenshot 2026-11-04 172954" src="https://github.com/user-attachments/assets/f00f5dda-7ddc-4e8e-8dbd-93ea2cbef334" />

<img width="472" height="581" alt="settingsmenucontroller" src="https://github.com/user-attachments/assets/7087d890-61a3-460e-ad29-d0e98dca1c8e" />

<img width="1620" height="1108" alt="IMG_4497" src="https://github.com/user-attachments/assets/76c88edb-a52c-4ed9-85fc-35ae9ac788db" />



# ((*3. Graphics Settings Implementation*))

Once the settings navigation was working, I began developing the Graphics panel.
The controls I worked with included a Texture Quality dropdown, a Shadow Distance dropdown and a Motion Blur toggle.
The Texture Quality and Shadow Distance controls use TextMeshPro dropdown components. I configured both dropdowns with three options: Low, Medium and High. This gives players a simple choice between different levels of graphical quality.
I created a separate C# script called GraphicsSettingsController to manage these controls. I decided to separate this functionality from SettingsMenuController because the scripts have different responsibilities. The navigation script manages which panel is visible, whereas the graphics controller manages the player's graphics preferences.
For texture quality, I used Unity's QualitySettings.globalTextureMipmapLimit property. This allows the selected dropdown value to affect the texture mipmap limit.
For shadow distance, I used QualitySettings.shadowDistance. I assigned different values to each dropdown option:
Quality option
Shadow distance
Low
25
Medium
50
High
100

These values provide different shadow distances depending on the player's selection. Lower settings can reduce the amount of shadow rendering required, while higher settings allow shadows to remain visible over greater distances.
I also connected the Motion Blur toggle to the graphics controller. At this stage, the toggle stores its selected state, although the actual visual effect still needs to be connected to the rendering system.

#  ((*4. JSON Saving and Loading*))

One of the most important parts of developing the graphics settings was making sure that the player's preferences would not disappear when the game was restarted.
To achieve this, I implemented JSON saving and loading in GraphicsSettingsController.
I created a serialisable class called GraphicsData, which stores three values:
Texture quality selection.
Shadow distance selection.
Motion Blur toggle state.
I used Unity's JsonUtility.ToJson() method to convert the settings data into JSON format. I used JsonUtility.FromJson() to convert the saved JSON data back into an object that the script can use.
The file is stored using Application.persistentDataPath. I chose this location because it is designed for application data that needs to remain available between game sessions.
When the settings controller starts, it checks whether a saved JSON file already exists. If the file exists, the script loads the saved values. If it does not exist, the script uses the default settings instead.
The loaded values are then applied to the dropdowns and toggle so that the interface displays the player's previously selected preferences.
I also used SetValueWithoutNotify() for the dropdowns and SetIsOnWithoutNotify() for the toggle. These methods allow the saved values to be restored without unnecessarily triggering the controls' change events during loading.
Whenever a player changes a graphics setting, the script updates the relevant value, applies the new setting and saves the updated data to the JSON file.
I tested this by changing the graphics dropdowns and Motion Blur toggle, stopping Play mode and starting it again. The selections were remembered successfully. This confirmed that the saving and loading system was working correctly during testing.

<img width="403" height="611" alt="JSON Save" src="https://github.com/user-attachments/assets/5e03ac17-9350-48bf-8869-7eb0e1568ebd" />


<img width="1010" height="2576" alt="IMG_4498" src="https://github.com/user-attachments/assets/9435da35-c7c6-4473-aab6-650de57648de" />


# ((*5. Investigating the Rendering Pipeline*))

While working on the graphics settings, I also investigated how Motion Blur could be connected to the actual game.
I checked the project's rendering configuration and confirmed that it uses the Universal Render Pipeline (URP). I then opened the sample game scene and located the Global Volume object. I confirmed that it already had a Volume Profile assigned.
I investigated adding a Motion Blur override through the Volume Profile. However, Motion Blur was not available in the override options I could see.
Rather than making unnecessary changes to the rendering configuration, I decided to leave this feature for further investigation.
This helped me understand that saving a toggle's Boolean value is not the same as applying the visual effect itself. The toggle currently remembers whether the player selected On or Off, but it still needs to be connected to the actual Motion Blur effect before it can fully function.


# ((*6. Problem Solving and Testing*))

Testing has been an important part of my development process. Instead of waiting until the entire settings system was complete, I tested individual features as I developed them.
The first major problem was the main menu button interaction issue. I investigated the EventSystem, Graphic Raycaster and button settings until the buttons responded correctly.
I also encountered an input system compatibility issue during earlier development. The project was configured to use Unity's newer Input System, while an earlier script attempted to use the older Unity input API. This helped me understand the importance of checking the project's input configuration before writing scripts that handle player input.
For the settings system, I tested the navigation between the four categories and confirmed that the correct panels appeared when their buttons were selected.
I then tested the graphics controls by changing their values and restarting Play mode. The saved selections were restored successfully, and the Console showed no red errors during these tests.
Testing each feature separately made it easier to identify problems and confirm that the implemented functionality worked before moving on to the next stage.

# ((*7. Current Progress and Future Development*))

At this stage, I have successfully completed several parts of the project.
Completed and tested:
Main menu button interaction.
Settings Scene layout.
Navigation between Graphics, Audio, Controls and Accessibility.
SettingsMenuController implementation.
Graphics dropdowns and toggle.
GraphicsSettingsController implementation.
Texture quality and shadow distance settings.
JSON saving and loading for graphics preferences.
Persistence of graphics selections after restarting Play mode.
Still requiring development or testing:
Connecting Motion Blur to the actual URP post-processing effect.
Implementing functional Audio settings.
Implementing functional Controls settings.
Implementing functional Accessibility settings.
Checking that saved settings are applied correctly throughout the gameplay scene.
Completing final testing and preparing the submission files.
My next priority is to continue developing the remaining settings categories. I also need to ensure that the saved preferences are applied correctly when moving between the settings scene and the gameplay scene.



# ((* 8. Conclusion and Reflection*))

Looking back at the work completed so far, I have developed a better understanding of how Unity UI components, C# scripts and game settings work together.
One of the most useful parts of the process has been learning how to troubleshoot problems independently. The initial button interaction issue required me to investigate several different UI components rather than assuming the buttons themselves were broken.
I have also learned the importance of separating scripts according to their responsibilities. Keeping navigation functionality in SettingsMenuController and graphics functionality in GraphicsSettingsController makes the project easier to organise and maintain.
Implementing JSON persistence has been another important achievement. Successfully saving and restoring the graphics selections demonstrated how player preferences can be stored between sessions rather than being reset every time the game starts.
Although some features still need to be completed, the main menu, settings navigation and graphics saving system provide a working foundation for the remaining development.
