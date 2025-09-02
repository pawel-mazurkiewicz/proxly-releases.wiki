# Common issues

## My Focus Mode rule is not working

First, ensure that the Proxly Focus Filter is permitted on desired Focus Mode(s).
To do that:
* Go to System Settings 
<img width="59" height="57" alt="image" src="https://github.com/user-attachments/assets/23d6878e-7bd4-432a-b05a-4f14902f291c" />

* Select "Focus" on the sidebar

<img width="214" height="138" alt="image" src="https://github.com/user-attachments/assets/91f15071-23ba-40b4-8bc2-eaf15a00f307" />

* Select Focus mode you'd like to use with Proxly (and ultimately repeat this and next steps for any other mode you'd like to use)
* Look to the bottom of the page for "Focus Filters"

<img width="485" height="204" alt="image" src="https://github.com/user-attachments/assets/c70f3a6e-1a59-43be-aac4-a8dd32419390" />

* Click "Add Filter"

<img width="486" height="507" alt="image" src="https://github.com/user-attachments/assets/e4bdc3cf-5a6e-402d-9d7f-17618ca26f2e" />

* Select Proxly
* Input a filter name - this technically can be whatever name you like and whatever you put in here you should use as condition in Focus Mode rule back in Proxly, but it is recommended to keep it the same as the Focus Mode name you want to use

<img width="493" height="521" alt="image" src="https://github.com/user-attachments/assets/d4e4ab86-ad80-4f06-a750-4c68160ba66f" />

If this is configured properly, Proxly should be able to act upon the state's change of that focus.

**** If the focus mode was changed before launching Proxly - Proxly will not react on focus change, you need to toggle it (turn focus mode off and on again) for the change to be recognized. This is due to Apple's API limitations. ****

If the Proxly is running while Focus Mode changes its state, then there shouldn't be any issue in recognizing it.

