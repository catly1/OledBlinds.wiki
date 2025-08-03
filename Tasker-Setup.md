1. Open Tasker, Navigate to the Tasks tab and press +

![1](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/1.jpg)

2. Put in a name for the task like: Open OLEDBlinds and then press the check button

![2](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/2.jpg)

3. Press the + button 

![3](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/3.jpg)

4. Type intent on the search box and select Send Intent.

![4](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/4.jpg)

5. On the Action field copy:

```
letterboxer.start
```

![5](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/5.jpg)

* OLEDBlinds will open with the last saved orientation. If Left and Right bars are desired, add these to the extra field.

```
right_left:true
```

* Scroll down and find the `Target` field. Set this to `Service`

6. Repeat 1 to 6 for creating the Task to close OLEDBlinds. On Step 2, name it "Close OLEDBlinds" and on step 5 put this in the action field instead:

```
letterboxer.stop
```

7. Press Back until you get back to the same page as Step 1. Press the Profiles Tab this time and then press +.

![6](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/6.jpg)

8. Select Application.

![7](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/7.jpg)

9. Select the Apps that you want OLEDBlinds on and then select the "Open OLEDBLinds" Task we made on the previous steps.

![8](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/8.jpg)

10. Once back on this screen, Press and hold the task we assigned on step 9 that has a green arrow and then select Exit Task.

![9](https://github.com/catly1/OledBlinds/blob/5a0614ff03747cb937bb5d83997165898e071bee/images/9.jpg)

11. Select the exit task and you are all done!