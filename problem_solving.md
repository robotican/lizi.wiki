# Problem Solving
If the self test wasn't finished successfully, you can open the diagnostics tool to get more details.
run lizi basic launch:  
```console
  $ roslaunch lizi lizi.launch  
```
and then run the diagnostics tool:
```console
  $ rosrun rqt_robot_monitor rqt_robot_monitor
```
If you run the diagnostics when everything is OK the diagnostics tool should look like this:  
  
![diagnostics](https://robotican.co/wp-content/uploads/2018/11/Capture.png)  
GPS sensor warning is normal - it is presented because it doesn't have Fix.

* there are 3 status levels:
1. OK
2. Warning
3. ERROR

In case the tool reports errors, please open issue in lizi's github [issue](https://github.com/robotican/lizi/issues) page.


[Home](home)