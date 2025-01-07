# Time Switch Wiki

For the time switch mod to work you must make 2 versions of every room where it should be possible to time switch (currently trying to time switch in a room that doesn't have a counter-part on the other timeline the game crashes, should be fixed soon)


## Room Name Formats

The rooms must be named in using a specific format, currently the format used can only be change manually in settings - triggers coming when they're ready

+ The "timeline" refers whether the room is in the past or the present, currently the only accepted characters are `a` and `b`

+ The "identifier" is the room's unique code which is shared across both timelines, an identifier can be a number `01` `02`, english letters `aa` `ab` or any other unicode character (it is however recommended to use characters found on the qwerty keyboard layout)

+ The "name" of the room can be whatever you want it to be, it can be as long as you want and it is where any stylegrounds references go when using stylegrounds' `only` and `exclude` properties


### Formats

**Simple** uses (1 character: timeline) (2 characters: identifier) (n characters: name)

***Examples:***

`a00-name` `a01-name` `a02-name`  
`b00-name` `b01-name` `b02-name`  

*With stylegrounds:*

`a00_name_s-x` `a01_name_s-x` `a02_name_s-x`  
`b00_name_s-y` `b01_name_s-y` `b02_name_s-y` 

![Screenshot 2024-12-29 194047](https://github.com/user-attachments/assets/bf815bcc-07e6-4d3e-99b3-99a75cfc436c)


<br>

**Clean** uses (3 characters: identifier) (n characters: name) (1 character: timeline)

***Examples:***

`01_-name-a` `02_-name-a` `02a-name-a` `02b-name-a` `03_-name-a`  
`01_-name-b` `02_-name-b` `02a-name-b` `02b-name-b` `03_-name-b`  

This format has the advantage of being listed in the correct order in loenn/ahorn/snowberry?

![Screenshot 2024-12-29 193459](https://github.com/user-attachments/assets/c392cdd4-582d-44ae-aa8d-462e7d281218)
