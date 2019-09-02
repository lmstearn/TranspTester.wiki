Welcome!

Looking for a foolproof of concept transparency tester?<br>
A common requisite of an operating system is for the provision of a raw function sandbox, somewhere to mix, match and combine the effects of functions for the specific task on hand. In the attempt to render transparent forms, this script offers up a hodgepodge made from basic GUI elements, three functions along with their various conditions and flags:<br>

`WinSet, ExStyle, ...`<br>
`WinSet, Transparent, ...`<br>
`WinSet TransColor, ...`<br>
`SetLayeredWindowAttributes`<br>
`UpdateLayeredWindow`<br>

The effects of moving the rendered forms across the default desktop is also examined, bearing in mind the virtual desktop in a multi-monitor environment requires additional consideration.<br>

## [Download](https://github.com/lmstearn/TranspTester/archive/master.zip)

## Usage:
Select controls, if any, for the tester form, then adjust the TranspTester settings, and press _Go_. Drag the form around with the mouse in the titlebar area. When the form with an overlay is closed or cancelled, the button is clicked to show the underlay form for the purposes of comparison.<br>
**Esc** mimics the _Cancel_ button, but it also quits the program from any msgbox interrupt, **F1** to reload either the test form or gui in focus.<br>
Check _Output Vars_ to output styles & attributes of the underlay form.<br>
Check _SO Example_ to handle the content offered at these [Stack Overflow](https://stackoverflow.com/questions/37033113/autohotkey-gui-with-embedded-html-and-transparent-background) and [AutoHotkey](https://www.autohotkey.com/boards/viewtopic.php?t=17444) questions.<br>
Check _Use Setlayer_ to use the `SetLayeredWindowAttributes` function exclusively for _Layering_.<br>

## Notes:
In TranspTester, the underlay form is always used to render all of the desired content, the overlay form serves as a filter alone. It can be seen that applying effects to the overlay may not be necessary, and the inclusion of any other overlay form is for no other purpose than an extra _TransColor_ pixel colour.<br>
Enumeration of the ActiveX controls was intended for the retrieval of the child window styles, at least one codebank would play host for a better method. In most cases the transparency methods in the parent window override those of the children, but the validity of this assertion remains to be tested.<br>
On W10, with no overlay form, the tester ActiveX form can be clicked-through on _TransColor_, with the titlebar also click-through when _Layered_. There is no click-through on a _Transparent_ selection alone, because the wrapped `SetLayeredWindowAttributes` function does not use `ULW_COLORKEY`.<br>
With image underlays, click-through occurs on _Layered_ with _Use Setlayer_ unchecked.<br>
Although slow mouse strokes work well with the sliders on this machine, adjustments were made to the mouse speed in an attempt to address suspected small slider (+ interval) length along with mouse driver issues.

## Wishlist:
Update the showing target form(s) with the settings on the main gui.<br>
Because UpdateLayeredWindow is called throughout window moves, consider algorithms for varying colours and transparency factors to demonstrate the function's capabilities.<br>
Consider the inclusion of [GDIPlus](https://www.autohotkey.com/boards/viewtopic.php?t=6517) functions.<br>
## Credits:<br>
Many thanks to the awesome AHK community. Helpful threads are referenced as comments in the script.<br>
## Further reading:<br>
* [1998 Dr. Dobbs Article on Transparency](https://marknelson.us/posts/1998/03/01/transparent-atl-controls.html)
* [Window Features](https://docs.microsoft.com/en-us/windows/win32/winmsg/window-features)
* [High-Performance Window Layering Using the Windows Composition Engine](https://msdn.microsoft.com/magazine/dn745861?f=255&MSPPError=-2147217396)
* [Reduce Graphics Flicker with Double Buffering for Forms and Controls](https://docs.microsoft.com/en-us/dotnet/framework/winforms/advanced/how-to-reduce-graphics-flicker-with-double-buffering-for-forms-and-controls)
* Proof of Concept: [Transparent Buttons](https://gist.github.com/AHK-just-me/5476195)
* Proof Of Concept: [Scrollable image list](https://autohotkey.com/board/topic/100333-proof-of-concept-scrollable-image-list-supports-gifs/)



