Walkthroughs allow you to play back a set of pre-recorded steps on the portal. If walkthroughs are available they will be shown in the `User Dashboard`.
If you are an admin user you will be able to record and edit walkthroughs.

## Recording
To record a walkthrough you must click `Make New Recording` on the `User Dashboard` panel (Remember you must be logged in **AND** an admin to do this. Once you have done this, some instructions will pop up and you should get yourself to the state that you want the portal to begin in. When you get to this stage you can go ahead and click `Record`. This will ask for a walkthrough title (Don't worry, you can change it later) and then start recording all of your actions to be replicated to the end user. When you have finished all of the steps you want to record you can click `Stop` and will be sent to the edit form.

## Editing
In the editing form you are able to change:
- `Title`.
- `Owner` (like with layers; you can make walkthroughs global or user specific)
- `Requires logged in user`. If this is selected, the walkthrough will attempt to log the user in before running the walkthrough.
- `Start Message`. This is the opening message that will be displayed to the user when they first load the walkthrough.

By clicking the `+` will add a `message` step to the walkthrough. These will diaplay a message focused on the given element selector or globally.

Each step (including messages) can be selected by clicking on the div (not contained items) and multiple can be selected by using `Ctrl+click` and `Shift+click` and deleted by clicking an `x` of one of the selected steps or pressing `Del`. Alternatively you can delete individual steps using the `x`.

Steps also contain variables that can be set:
- `Delay`. This is the number of seconds that you would like between the steps.
- `Message`. This is a message to be displayed after the step has taken place (in the case of `message` steps it will just be displayed)
- `Selector`. The selector of the element to attach the message to (greys out around the element). Clicking default will get the selector that the step effects mainly (if there is one at all).
- `Pause on this step`. As it sounds, this checkbox determines if the walkthrough should pause on this step (useful when displaying messages).
- `Click element to continue`. If the walkthrough pauses on this step **AND** has a selector, it will allow the user to click on the element to runt the next step at well as the `Continue` button.

When you have made all of your changes, you can click `Test` to open the walkthrough in a new window to see how well it works. If you are happy with how the walkthrough looks then you can click `Submit` to save it. If you want to cancel, you can click `Cancel` or the `X`.

## Playback
To play a walkthrough you can select one from the dropdown on the User Dashboard panel. once you select it the start text will be shown. you can then use the controls to go through the walkthrough. You can change the playback speed to:
- `Manual Pace` to make sure you have to click at every step.
- `Recorded Pace` to play at the pace that the recorder intended.
- `Full Speed` to throw caution to the wind and rocket through the walkthrough.

You can also control the walkthrough using keyboard controls. `UP` and `LEFT` keys are used to go back a step. `Right` and `Down` keys are used to go forward. Pressing `SPACE` or `ENTER` will pause/play the walkthrough.

When the walkthrough ends, you will be able to carry on from where you are, or go back to how it was before. If you want to stop the walkthrough early, click the `X`.

## Management
As a logged in admin you will be able to manage walkthroughs. To do this, click `Manage Walkthroughs` on the User Dashboard panel. This will bring up a list of all of the walkthroughs. You are then able to edit or delete the walkthroughs.