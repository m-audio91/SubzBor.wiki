# Quick Start Guide
### in English, [نسخه فارسی](https://github.com/m-audio91/SubzBor/wiki/%D8%B1%D8%A7%D9%87%D9%86%D9%85%D8%A7%DB%8C-%D8%B3%D8%B1%DB%8C%D8%B9)  
 
A note on steps 2 to 4:  
They are optional. you can always input your timings with your keyboard and mouse. but it is time consuming.

***

1. Open your subtitle by dragging it to SubzBor's main window or by using the button with folder icon.  
![Image of SubzBors opensubtitlebutton](https://github.com/m-audio91/SubzBor/raw/master/extra/wikifiles/opensubtitlebutton.gif) 
2. Open your "frame accurate" video editor program and make it display it's timecode values as `Hour:Minute:Second.millisecond` (`:` and `.` separators can be anything your program provides to you). Note: some programs like adobe [primiere has different syntax](http://www.peachpit.com/articles/article.aspx?p=2102372&seqNum=3) like `Hour;Minute;Second;FrameNo`. in those cases you are forced to copy only these part: `Hour;Minute;Second` which means one second accuracy so you may use SubzBor's +Delay -Hurry feature to sync some parts.  
3. Open SubzBor, click on (**+**) button and set input timecode format to match the format of your video editor program.  
![Image of SubzBors timecodeformatdialog](https://github.com/m-audio91/SubzBor/raw/master/extra/wikifiles/timecodeformatdialog.gif)  
4. Copy `start` timecode of the first part you've selected to keep, and click the upper paste button in the "Timings editor dialog" of SubzBor (**+**). then Copy `end` timecode and paste it using the lower paste button.  
![Image of SubzBors timingseditordialog](https://github.com/m-audio91/SubzBor/raw/master/extra/wikifiles/timingseditordialog.gif)  
hit OK and you'll see it added to the timings list.  
![Image of SubzBors timingslist](https://github.com/m-audio91/SubzBor/raw/master/extra/wikifiles/timingslist.gif)  
now add the rest of parts like the first part. and remember, the order should be first to last. 
5. Hit the Split button.  

***

**Don't miss [video tutorials](https://github.com/m-audio91/SubzBor/wiki/Video-Tutorials)!**