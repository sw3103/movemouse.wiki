## Enable Move Mouse Only During Working Hours
If you would like to leave Move Mouse running the whole time, but you only want it to be active during your working hours, you can achieve this using [Blackouts](https://github.com/sw3103/movemouse/wiki#blackouts).

I am going to use a typical Monday - Friday 8:00 am - 6:00 pm working week as an example, but you should be able to customise this to suit whatever your working hours are using one or more Blackout windows. In this example I will also assume Move Mouse should not be active over the weekend.

1. Add a Blackout window that starts at the end of your working day (6:00 pm), and will carry through the night until your next working (14 hours). This window should be active every day.

2. Add a second Blackout window that will be active only on Saturday and Sunday to essentially fill the gaps from the first Blackout window (8:00 am for 10 hours).


<img src="https://github.com/sw3103/movemouse/blob/master/Images/example_workinghours_settings.png" width="640">

Here is how your two Blackout windows combine to only allow Move Mouse to be active during your working hours.

<img src="https://github.com/sw3103/movemouse/blob/master/Images/example_workinghours_grid.png">