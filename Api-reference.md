# Api reference
In this section, you can see all the methods you can invoke from Unity and how to use them.


## Opening and closing the wear app
`void OpenWearableApp()`             
`void CloseWearableApp()`   

Using these methods, you can open or close the smartwatch app.
These methods are automatically invoked when opening and closing the phone application

Example:            
`currentActivity.Call("OpenWearableApp")`


## Creating toast in mobile
`void createShortToast(String message)`     
`void createLongToast(String message)`      

Using these methods, you can create a Toast in the mobile, as a param receive the message to show.          
The difference between the methods is the duration of the Toast.
Example:            
`currentActivity.Call("createShortToast", "Hello World!!")`


## Creating toast in wear
`void createShortToastWear(String message)`               
`void createLongToastWear(String message)`
     

Using these methods, you can create a Toast in the wear, as a param receive the message to show.             
The difference between the methods is the duration of the Toast.
           
Example:            
`currentActivity.Call("createShortToastWear", "Hello World!!")`



## Changing Wear Interface
`void setWearInterface(String IDView)`

This method change the wear view, as a param receive the ID of the view desired.    
You can see all the id and views at the folowing table.

|ID View|Wear View|ID View|Wear View   |
|:-:|:-:|:-:|:-:|
|Pad           |![Pad view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/Pad.png?raw=true)   |PadWithButton           | ![Pad with button view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/PadWithButton.png?raw=true)     |
|VerticalPad   |![Vertical pad view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/VerticalPad.png?raw=true)    |VerticalPadWithButton   |![Vertical pad with button view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/VerticalPadWithButton.png?raw=true)    |
|HorizontalPad |![Horizontal pad view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/HorizontalPad.png?raw=true)    |HorizontalPadWithButton |![Horizontal pad with button view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/HorizontalPadWithButton.png?raw=true)    |
|Joystick      |![Joystick view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/Joystick.png?raw=true)    |TextView                |![Text view](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/TextView.png?raw=true)    |

If the IDView is different to all previous ID's, the view in the wear will be a textview with this ID as the text.

Example:            
`currentActivity.Call("setWearInterface", "Read the instructions.\nTap the screen to continue")`

## Getting the current wear interface ID
`String getWearInterface()`         

Using this method, you get the id of the current wear view.
         
Example:            
`string button=currentActivity.Call<string>("getWearInterface")`

## Getting the button pressed
`String getButtonPressed()`     

Using this method, you can receive the button currently pressed.       
The button pressed can be Center, Up, Down, Right, Left or None.

If user press the text in TextView, this method never returns TextView. So if you want to control this click, you must use listeners, see the next section.
         
Example:            
`string button=currentActivity.Call<string>("getButtonPressed")`


## Getting the joystick values
`float[] getJoystickValues()
`     

Using this method, you can receive the normalized joystick values.      

![Joystick normalized values](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/AndroidWearViews/JoystickNormalizedValues.png?raw=true)   


Example:            
`float[] jvalues=currentActivity.Call<float[]>("getJoystickValues");`                       
`float x= jvalues[0], y= jvalues[1];`

## Activing or Deactiving the orientation
`public void ActiveOrientationSensors()`     
`public void DeActiveOrientationSensors()`

Using this methods, you can active or desactive orientation sensors. If you active it, remember
if you activate them, remember to switch off(calling DeActiveOrientationSensors) when you don't need in order to save battery.

Example:            
`currentActivity.Call("ActiveOrientationSensors");`  


## Getting the orientation values
`float[] getOrientationValues()`     

Using this method, you can receive the orientation values in radians.   
         
Example:            
`float[] orientation=currentActivity.Call<float[]>("getOrientationValues");`    
`float yaw = orientation[0], pitch = orientation[1], roll = orientation[2];`

## Adding listeners
`void addJoystickListener(String object, String function)`                
`void addButtonPressListener(String object, String function)`             
`void addButtonReleaseListener(String object, String function)`        
`void addOrientationListener(String object, String function)`             
`void addConnectionListener(String object, String function)`        
`void addDisconnectionListener(String object, String function)`
    
```diff
- ....TODO.....
```


## Removing listeners
`void removeJoystickListener(String object)`                
`void removeButtonPressListener(String object)`             
`void removeButtonReleaseListener(String object)`        
`void removeOrientationListener(String object)`             
`void removeConnectionListener(String object)`        
`void removeDisconnectionListener(String object)`
    
```diff
- ....TODO.....
```



## Removing all listeners
`void removeListeners(String object)`             
`void ClearAllUnityListeners()`     
```diff
- ....TODO.....
```

